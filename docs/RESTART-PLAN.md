# Arya OS — Restart Plan

## Product goal

Arya OS is a Debian-based, 64-bit desktop operating system with a calm, polished console-inspired experience: macOS-like application iconography and dock, Windows 11-style desktop workflows, and a PlayStation 5-inspired full-screen launcher. Visual references supplied by the owner are the source of truth for detailed styling; do not substitute unrelated mockups.

The project must ship working software, not screenshots presented as implemented features.

## Hardware-first target

Primary validation machine:
- Dell Inspiron 1525
- Intel Pentium Dual-Core T3200, x86_64
- 4 GiB RAM
- Intel GM965 / GMA X3100 (PCI 8086:2A02)
- Broadcom BCM4312 / Dell Wireless 1395 (PCI 14e4:4315)
- Marvell Yukon 88E8040 Ethernet (PCI 11ab:4354)
- Legacy BIOS

The first release prioritizes a lightweight, bootable Debian 13 (Trixie) amd64 image. Legacy BIOS is the first required boot target. UEFI can be added after the initial machine boots reliably.

## Non-negotiable safety rules

1. Never instruct the owner to erase or repartition the internal drive as an early test.
2. Build the ISO in GitHub Actions and test it in a VM first.
3. Test the ISO from USB before considering installation.
4. Writing an ISO to USB erases that USB; clearly warn and obtain confirmation before giving write instructions.
5. Do not claim boot, Wi-Fi, audio, graphics, installer, Windows-app, or gaming compatibility until the relevant test passes.
6. Keep Windows untouched during initial development and validation.

## Product architecture

### Base system
- Debian 13 amd64, XFCE as the lightweight initial desktop.
- Keep memory, CPU, and GPU overhead low.
- Use firmware packages and kernel drivers appropriate to the target hardware.
- Maintain a real installable image, not just a desktop theme.

### Arya Shell (visual experience)
- Custom wallpaper, icon theme, dock, launcher, window styling, widgets, login experience, and gentle UI sounds.
- PS5-inspired launcher navigation and transitions.
- macOS-inspired icon language without copying proprietary assets.
- Each visual feature must be implemented as a working component where applicable.

### Arya Tool (assistant)
- Persistent, unobtrusive edge launcher that opens a half-screen assistant panel.
- Chat, screenshot/image and file attachments, coding help, and system diagnostics.
- Tool use must be permissioned: explain actions, request confirmation for risky commands, and never silently delete files, install software, or transmit private files.
- Keep model/API credentials out of Git; use a secure local settings flow.
- Prefer an online capable model for reasoning; the target laptop is not suitable for running a large model locally.

### Gaming Mode
- Per-application profile with measurable, reversible settings.
- Show which optimizations are available and which are unsupported.
- Do not promise modern game performance on Intel GMA X3100; test compatibility per game.
- Wine/Proton support is application-specific and does not guarantee anti-cheat compatibility.

## Delivery phases

### Phase 0 — Baseline and build reliability
- Audit current repository and live-build configuration.
- Make the ISO build reproducible in GitHub Actions.
- Validate ISO structure, Legacy BIOS boot files, installer payload, and checksum.
- Add a VM boot smoke test where practical.

### Phase 1 — Hardware-compatible installable base
- Verify live desktop, display resolution, keyboard, storage, Ethernet, Wi-Fi firmware, and audio.
- Add first-boot hardware diagnostics and clear troubleshooting notes.
- Test USB live session before any disk installation.

### Phase 2 — Arya visual shell
- Implement the theme, icons, dock, launcher, transitions, and sound assets.
- Measure RAM/CPU use on the target machine.
- Add login and settings integration only after the desktop is stable.

### Phase 3 — Arya Tool
- Build the assistant panel and attachment flow.
- Add model-provider configuration without committing secrets.
- Add safe, explicit, auditable computer-control actions.

### Phase 4 — Gaming profiles and compatibility
- Add reversible per-app performance profiles.
- Publish tested application/game compatibility notes.
- Treat unsupported hardware and games honestly.

## Definition of done for the first milestone

A release candidate is not considered ready until:
- GitHub Actions completes the ISO build successfully.
- The ISO passes structural and checksum validation.
- A VM can boot the live desktop and launch the installer.
- The owner confirms USB boot on the Dell without changing the internal disk.
- Hardware checks are recorded, including any limitations.

## Working style

The owner is a beginner and needs short, numbered, plain-language instructions. Explain exactly what to click or copy, one step at a time. Never assume they know Linux or Git terminology.
