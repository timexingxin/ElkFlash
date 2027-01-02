<div align="center">

<img src="assets/logo.png" width="96" alt="ElkFlash Logo" />

# ElkFlash

**ElkCore Core Scheduling & Low-Latency Windows Tuning Workbench for AMD, Intel & NVIDIA**

<p>
  <a href="./README.md"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/lang-zh-switch-dark.svg" /><img src="./assets/lang-zh-switch-light.svg" alt="简体中文" height="30" /></picture></a>
  <a href="./README.en.md"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/lang-en-active-dark.svg" /><img src="./assets/lang-en-active-light.svg" alt="English" height="30" /></picture></a>
</p>

<p>
  <a href="https://elkflash.com/en/"><strong>ElkFlash Official Website</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/timexingxin/ElkFlash/releases/tag/v2.1.1"><strong>Download v2.1.1</strong></a> &nbsp;·&nbsp;
  <a href="./SECURITY-AND-TRUST.en.md"><strong>Security &amp; Trust</strong></a> &nbsp;·&nbsp;
  <a href="./tools/Verify-ElkFlashTrust.ps1"><strong>MIT Static PE Auditor</strong></a> &nbsp;·&nbsp;
  <a href="./open-specs/lite-safe-tweaks-manifest.json"><strong>Open Lite Tweaks Manifest</strong></a>
</p>

</div>

> **Repository Scope Notice (Closed-Source Binary Release Hub + MIT Open Verification Layer)**: This repository publishes official ElkFlash release binaries, security disclosures, and independent verification tools. **It does not contain proprietary C#/TypeScript application source code.** To maximize verifiability without leaking commercial IP, we open-source under the **MIT License** our zero-load content-level PE/metadata auditor ([`tools/Verify-ElkFlashTrust.ps1`](./tools/Verify-ElkFlashTrust.ps1)) and the complete machine-readable manifest of every OS tweak ElkFlash Lite can write ([`open-specs/lite-safe-tweaks-manifest.json`](./open-specs/lite-safe-tweaks-manifest.json)). See [`LICENSE`](./LICENSE) for full EULA/hardware disclaimers and [`THIRD-PARTY-NOTICES.md`](./THIRD-PARTY-NOTICES.md) for third-party attributions (including MPL-2.0).

---

## 1. What ElkFlash Does

On modern heterogeneous CPUs (AMD single/dual-CCD 3D V-Cache and Intel 12th–15th Gen P+E+LP-E), 1% low frame drops and frametime spikes are frequently driven by background thread contention, cross-CCD cache migration, and high-polling peripheral interrupts. ElkFlash ships two physically isolated editions:

- **ElkFlash Lite (Free Forever · Zero Kernel Drivers · Zero Startup UAC)**: Designed for everyday competitive players. Pure user-mode Win32 `CPU Sets` ElkCore 3-tier scheduling (`G0 Gentle` / `S1 Focus` / `D2 Dual-Engine`), background quarantine pool, 110 snapshot-reversible safe OS tweaks, 0.50 ms timer guard, two-stage Priority-0 Standby memory purge, and official NVAPI driver-profile suites for *VALORANT*, *Delta Force*, and *CS2*.
- **ElkFlash Pro (Free Preview Now · Full Hardware Workbench)**: Includes everything in Lite (with 1-click lossless rule & snapshot import), adding all 5 scheduler tiers (`X3 Apex` and `P0 PureCore`), PresentMon A-B-A frametime comparison lab, an isolated toggleable hardware subprocess (AMD SMU/PBO/CO, 10 allowlisted Intel MSRs (6 writable), DDR5 timing inspection, native NVAPI/NVML NVIDIA GPU OC & fan control with 45 s boot/TDR fuse), and a BYO-ISO driver-backup staging workbench.

<div align="center">
  <img src="assets/lite-home.webp" width="96%" alt="ElkFlash Lite Home" />
  <p><sub>ElkFlash Lite: physically zero kernel drivers, zero startup UAC, user-mode ElkCore core scheduling and reversible low-latency tuning</sub></p>
</div>

<div align="center">
  <img src="assets/overview.webp" width="96%" alt="ElkFlash Pro Overview" />
  <p><sub>ElkFlash Pro: hardware inventory, per-core live clocks/undervolt telemetry, and on-demand isolated hardware worker</sub></p>
</div>

---

## 2. Risk Boundaries & Honest Disclosures

1. **Authenticode Code Signing (Currently Unsigned)**: Community builds (`ElkFlashLite.exe`, `CoreForge.Host.exe`, `CoreForge.HardwareWorker.exe`, `ElkFlash-Setup-win-x64.exe`) are **currently unsigned** (`Status=NotSigned`), so Windows SmartScreen may show an "Unknown Publisher" prompt. The build pipeline natively supports `signtool.exe` and Azure Trusted Signing; this notice will be updated once commercial signing is active.
2. **Anti-Cheat Disclaimer**: ElkFlash never injects DLLs, never hooks rendering pipelines, and never reads or writes game process memory; it relies strictly on documented Windows user-mode scheduling and official vendor driver APIs. **However, ElkFlash is not endorsed, certified, or affiliated with any anti-cheat vendor (ACE, Riot Vanguard, EAC, BattlEye).** Anti-cheat policies may change without notice; using scheduling tools with protected games is strictly at your own risk.
3. **Hardware & Firmware Risk (Pro Only)**: CPU undervolting/power limits, GPU overclocking, and DDR5 timing tuning depend on individual silicon quality and cooling and may cause instability or boot failures requiring Clear CMOS. All hardware writes are user-initiated and preceded by local snapshots.
4. **Compliance Policy (Zero Modded OS Images / Zero KMS Activation)**: ElkFlash **never hosts, bundles, redistributes, or vouches for third-party modified Windows images** (the Pro reinstall helper accepts official Microsoft BYO-ISOs / user-supplied local images only) and **has completely removed all public/custom KMS activation and `/skms` execution paths** (the UI license panel provides read-only Windows SLC inspection with a link to Windows Activation Settings; Pro retains only a guarded local diagnostic and optional genuine retail/OEM key backend interface protected against overwriting permanent licenses).
5. **Internal Verification Scope**: The `5,079` automated tests and code reviews cited in release notes reflect internal engineering verification rather than a published third-party audit report. External reviewers can independently inspect released archives using the MIT-licensed static PE auditor below, Sysinternals `ProcMon`, and VirusTotal.

---

## 3. Choose Your Edition in 10 Seconds

| Dimension | ElkFlash Lite (Recommended for Most Players) | ElkFlash Pro (Enthusiasts & Full Workbench) |
| :--- | :--- | :--- |
| **Kernel Drivers** | **Physically Zero** (0 `.sys`, 0 `PawnIO`, 0 `HardwareWorker`) | On-demand open-source signed **PawnIO** (strictly 0 `WinRing0` / `RTCore64`) |
| **Startup Privileges** | `asInvoker` (standard user, zero startup UAC prompt) | `requireAdministrator` (hardware worker toggleable from toolbar) |
| **ElkCore** | Pick by goal (Balanced / Steadiest) or one of 3 user-mode tiers (`G0 Gentle` / `S1 Focus` / `D2 Dual-Engine`) + Core Pool | Pick by goal (Balanced / Steadiest) or any of 5 tiers (adds `X3 Apex` & `P0 PureCore`) + MSI interrupt pinning |
| **OS Tuning** | 110 declarative safe rules ([`open-specs/`](./open-specs/lite-safe-tweaks-manifest.json)) | Full 394 OS tweaks + NVIDIA DRS profiles + PresentMon A-B-A lab |
| **Hardware OC / GPU** | Excluded at build time & hard-blocked server-side | AMD SMU/APCB, 10 allowlisted Intel MSRs (6 writable), native NVAPI GPU OC & fan control |
| **Pricing & License** | Free forever · Proprietary EULA ([`LICENSE`](./LICENSE)) | Free preview now · Proprietary EULA ([`LICENSE`](./LICENSE)) |

> **Side-by-Side Coexistence Note**: Lite and Pro keep isolated data folders, scheduled tasks, and update channels, and Lite automatically yields active ElkCore scheduling when Pro is scheduling; because OS registry/BCD/driver settings apply system-wide, running one edition at a time is recommended for daily use.

<div align="center">
  <img src="assets/scheduler.webp" width="96%" alt="ElkCore" />
  <p><sub>ElkCore & topology view: maps game domains to optimal cache/P-cores and isolates background tasks</sub></p>
</div>

---

## 4. Download `v2.1.1` & Offline Static Verification

> Official binaries are published via [GitHub Releases `v2.1.1`](https://github.com/timexingxin/ElkFlash/releases/tag/v2.1.1). Every archive includes `LICENSE`, `THIRD-PARTY-NOTICES.md`, `SECURITY-AND-TRUST.md`, `SHA256SUMS.txt`, and `build-provenance.json`.

| Release Asset | Target Audience | Size | SHA-256 Checksum | Download |
| :--- | :--- | :--- | :--- | :--- |
| **ElkFlash Lite (Zero-Driver)** | Most competitive gamers (no startup UAC) | `74.45 MB` | `fe36bfa32519a88d1f74133e64819af85a154ce50fd4538d60e1150fd5f9d39d` | [`ElkFlashLite-Portable-win-x64.zip`](https://github.com/timexingxin/ElkFlash/releases/download/v2.1.1/ElkFlashLite-Portable-win-x64.zip) |
| **ElkFlash Lite Installer** | Start Menu entry and uninstaller (no UAC) | `143.64 MB` | `39ce4060e0928ba0be3c21e5b49a7b9d534d2a821d2e2760fc6ed2092722720c` | [`ElkFlashLite-Setup-win-x64.exe`](https://github.com/timexingxin/ElkFlash/releases/download/v2.1.1/ElkFlashLite-Setup-win-x64.exe) |
| **ElkFlash Pro Installer** | Full hardware & benchmark workbench | `196.78 MB` | `5b0cfbc6c8c3ff274290e076b9de938989c30f8a3aca9c7040537bd505216389` | [`ElkFlash-Setup-win-x64.exe`](https://github.com/timexingxin/ElkFlash/releases/download/v2.1.1/ElkFlash-Setup-win-x64.exe) |
| **ElkFlash Pro Portable** | USB / portable evaluation | `124.09 MB` | `af92965f068776c8e32545d2bb6a09aa67bd8fa80fa172a475849060a4f30411` | [`ElkFlash-Portable-win-x64.zip`](https://github.com/timexingxin/ElkFlash/releases/download/v2.1.1/ElkFlash-Portable-win-x64.zip) |
| **Unified Checksums** | Offline verification | `386 B` | `3b55d7e5606b308de4e686eab1c1633cea0b2c75d9eb487144d451571feffaa1` | [`SHA256SUMS.txt`](https://github.com/timexingxin/ElkFlash/releases/download/v2.1.1/SHA256SUMS.txt) |
| **ES256 Signed Manifest** | Signature verification | `845 B` | `bbfc72d6abc21756df235556d3b5b0f211a0e7dce84b842e33a1d967fecd26e2` | [`release-manifest.efm1`](https://github.com/timexingxin/ElkFlash/releases/download/v2.1.1/release-manifest.efm1) |

- **ES256 Release Manifest Public Key Fingerprint (SPKI SHA-256, `keyId: elkflash-release-2026-v1`)**: `c75d6031a0ecfc9ce52e96fb21d38bdb03aa4906d456d870fad6b623a5468206` (matches [`/.well-known/elkflash-release-signing-key.txt`](https://elkflash.com/.well-known/elkflash-release-signing-key.txt) and the key embedded in `Verify-ElkFlashTrust.ps1`)
- **Pinned Embedded Third-Party Signed Binaries (verified via `WinVerifyTrust` prior to execution)**:
  - `MicrosoftEdgeWebview2Setup.exe` (`CN=Microsoft Corporation`): `32b9a5803be0d338b20f3faf9bd0932bead82320158c03d3807eddca081494b4`
  - `PawnIO_setup.exe` (**Pro only**, `CN=namazso.eu, O=namazso`): `1f519a22e47187f70a1379a48ca604981c4fcf694f4e65b734aaa74a9fba3032`
  - `IntelMSR.bin` (**Pro only**, `PawnIO.Modules 0.2.12`): `30a5a302283de1e080dfee99e686eca91d7e53e911095cb91a320fb961f1ce12`

### Run Content-Level Static PE Verification Before Executing Any Binary

```powershell
# Pure in-memory read-only audit (zero temp DLLs on disk, zero Assembly.Load):
# Verifies SHA256SUMS (with path-traversal rejection), inspects every PE header, .NET Single-File Bundle entry,
# ECMA-335 ManifestResource byte payload, and app P/Invoke table — proving 0 kernel drivers (Subsystem=NATIVE / ntoskrnl),
# 0 unexpected embedded PEs, and 0 memory-injection / driver-installation APIs in ElkFlash Lite.
powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\Verify-ElkFlashTrust.ps1 -ArtifactsDir .
```

---

## 5. Documentation & Open Specifications

- [Security Architecture, Privilege Boundaries &amp; Network Disclosure](./SECURITY-AND-TRUST.en.md)
- [Public Verifiable Trust Evidence, Code-Signing Runbook &amp; Commercial IP Boundary](./docs/PUBLIC-VERIFICATION-AND-IP-BOUNDARY.en.md)
- [Multi-Platform Hardware &amp; Anticheat Compatibility Matrix](./docs/HARDWARE-COMPATIBILITY-MATRIX.en.md)
- [Reproducible PresentMon A-B-A Benchmark Protocol](./docs/BENCHMARK-AND-BETA-PROTOCOL.en.md)
- [ElkFlash Lite 110-Rule Transparent OS Tweaks Manifest (JSON)](./open-specs/lite-safe-tweaks-manifest.json)
- [Dual-Scope License &amp; EULA (`LICENSE`)](./LICENSE) · [Third-Party Software Notices (`THIRD-PARTY-NOTICES.md`)](./THIRD-PARTY-NOTICES.md)
