
**One line:** a staged plan to take LazyOS from "boots in QEMU" to "boots on
a real x86_64 PC," closing the gaps between QEMU's fixed virtual hardware and
the variability of real firmware, chipsets, and devices.

## Current baseline (honest gaps)

LazyOS today boots via the `bootloader` crate on QEMU with a legacy PIC (no
APIC/ACPI), PIT timing, PS/2 keyboard/mouse, ATA-PIO and legacy virtio-blk
block drivers, and a framebuffer handed to it by the bootloader. All of this
is tuned to QEMU's well-behaved emulation:

| Area | Today | Real-hardware gap |
|---|---|---|
| Firmware/boot | BIOS/MBR via `bootloader`, UEFI target present but unverified | Most modern PCs are UEFI-only (CSM disabled); need USB-bootable GPT/ESP image |
| Interrupts | 8259 PIC only, PIT @ 100 Hz | Real chipsets expect ACPI-discovered APIC/IOAPIC; PIC may be absent or wired differently |
| Storage | ATA PIO (read-only), legacy virtio-blk (QEMU/virt only) | Real disks are AHCI (SATA) or NVMe; virtio doesn't exist on bare metal |
| PCI | Legacy 0xCF8/0xCFC config mechanism | q35/real chipsets need PCIe MMCONFIG for full enumeration |
| Input | PS/2 keyboard/mouse | Many modern laptops have no PS/2 controller; need USB HID fallback |
| CPU | Single CPU, no ACPI/APIC discovery | Need e820/UEFI memory map handling, CPUID feature gating, optional SMP/AP parking |

## Phase 0 — Make QEMU closer to reality first (cheap, de-risks everything)

- Boot with `-M q35 -cpu host` (not default `-M pc`) and both OVMF (UEFI) and
  SeaBIOS (BIOS), to catch MBR-only/BIOS-only and legacy-PCI-only assumptions
  before touching real hardware.
- Run with real KVM timing (not just TCG) to catch PIT/IRQ timing races that
  don't show up in QEMU's deterministic TCG mode.
- Treat `-M q35` (PCIe/MMCONFIG) as a standing addition to the local/CI matrix
  alongside the current `-M pc` runs.

## Phase 1 — Boot path & firmware

1. **UEFI support.** Finish/verify the `x86_64-unknown-uefi` `bootloader`
   entry path; build both a BIOS/MBR image and a UEFI (`BOOTX64.EFI` on a FAT
   ESP) image from the same `build.rs`.
2. **USB boot.** Write the image as GPT+ESP (or hybrid MBR) so it's directly
   `dd`-able to a USB stick — real machines boot from USB far more often than
   from a fixed virtual disk.
3. **Framebuffer robustness.** Fully derive geometry/pixel format from
   `BootInfo` rather than assuming a fixed layout (real GOP modes vary in
   pitch and channel order); add a text-only fallback if no usable
   framebuffer is reported.

## Phase 2 — Interrupts & timing

1. **ACPI parsing** (RSDP → MADT → FADT) to discover the real Local
   APIC/IOAPIC layout, CPU count, and legacy-device presence flags.
2. **APIC + IOAPIC** support alongside (eventually instead of) the PIC-only
   IDT setup, since real hardware increasingly disables or non-identically
   wires the legacy PIC.
3. **Timing source.** TSC calibration (CPUID leaves 0x15/0x16 or the ACPI PM
   timer) and/or HPET — PIT precision and SMI behavior vary across real
   chipsets in ways QEMU never reproduces.

## Phase 3 — Storage

1. **AHCI driver** — the single biggest real-hardware gap. Nearly all modern
   PCs expose SATA via AHCI, not legacy ATA PIO or virtio (virtio is
   virtualization-only).
2. **NVMe driver** (stretch) for hardware with no SATA controller at all.
3. **PCIe MMCONFIG** access to enumerate AHCI/NVMe BARs on real/q35-style
   chipsets.
4. Keep ATA/virtio as the QEMU dev/test path; register AHCI/NVMe in the same
   `BlockDevice` registry so `fs::init` picks whichever is present.

## Phase 4 — Input & misc devices

1. PS/2 still works on much real hardware but is being phased out; add a
   minimal polling-mode USB HID (UHCI/EHCI/XHCI) keyboard path as a fallback.
2. Detect PS/2 controller absence via the ACPI FADT boot-architecture flags
   instead of assuming it's always present.

## Phase 5 — CPU/memory robustness for arbitrary hardware

1. Validate CPUID features (NX, SSE, etc.) before enabling them; fail soft
   and log rather than triple-fault on unsupported CPUs.
2. Consume the real e820/UEFI memory map (fragmented, with reserved
   ACPI/SMM/MMIO regions) instead of an assumed layout.
3. SMP bring-up (INIT-SIPI-SIPI) is optional for "boots at all," but AP cores
   should at least be safely parked rather than causing undefined behavior on
   the many-core hardware that's now universal.

## Phase 6 — Validation loop

- Add a serial-log-capture path for real hardware (UART or USB-serial
  adapter) so the existing `TEST:<name>:PASS|FAIL` protocol stays
  machine-checkable off real hardware, since QMP/screenshot tooling only
  works against QEMU.
- Start with a permissive BIOS-capable/SATA machine, then move to a modern
  UEFI-only, NVMe-only target as the stretch goal.
- Keep every Phase 0 QEMU-hardening flag in CI permanently so regressions are
  caught long before a physical boot attempt.

## Suggested sequencing

UEFI boot + ACPI/APIC (unlocks everything downstream) → AHCI (storage on
real disks) → framebuffer robustness → USB HID fallback → SMP/AP parking →
first real-hardware boot on permissive BIOS+SATA hardware → iterate toward
UEFI-only/NVMe-only modern hardware.

This spans boot, interrupts, storage, and CPU bring-up at once, so it should
be tracked as its own staged roadmap item (its own S-number) alongside the
pillars in [[Platform Plan]], with implementation detail split into
per-subsystem docs under `docs/architecture/` as each phase lands.
