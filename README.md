<div align="center">

<img src="assets/logo.png" width="96" alt="ElkFlash Logo" />

# ElkFlash

**面向 AMD / Intel / NVIDIA Windows 平台的 ElkCore 核心调度与低延迟调优工作台**

<p>
  <a href="./README.md"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/lang-zh-active-dark.svg" /><img src="./assets/lang-zh-active-light.svg" alt="简体中文" height="30" /></picture></a>
  <a href="./README.en.md"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/lang-en-switch-dark.svg" /><img src="./assets/lang-en-switch-light.svg" alt="English" height="30" /></picture></a>
</p>

<p>
  <a href="https://elkflash.com/"><strong>ElkFlash 官网</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/timexingxin/ElkFlash/releases/tag/v2.1.1"><strong>下载 v2.1.1</strong></a> &nbsp;·&nbsp;
  <a href="./SECURITY-AND-TRUST.md"><strong>安全与信任披露</strong></a> &nbsp;·&nbsp;
  <a href="./tools/Verify-ElkFlashTrust.ps1"><strong>MIT 静态 PE 审计脚本</strong></a> &nbsp;·&nbsp;
  <a href="./open-specs/lite-safe-tweaks-manifest.json"><strong>公开 Lite 调优清单</strong></a>
</p>

</div>

> **仓库性质声明（闭源商业软件发布仓 + MIT 开源验证层）**：本仓库为 ElkFlash 桌面客户端的官方发行说明、安全文档与独立验证工具仓，**不含 C#/TypeScript 客户端闭源源码**。为降低闭源系统工具的信任门槛，本仓库以 **MIT 协议** 开源独立内容级静态 PE/导入表校验脚本（[`tools/Verify-ElkFlashTrust.ps1`](./tools/Verify-ElkFlashTrust.ps1)）与 Lite 允许写入的完整系统调优声明式清单（[`open-specs/lite-safe-tweaks-manifest.json`](./open-specs/lite-safe-tweaks-manifest.json)）；软件使用条款、硬件免责与第三方开源许可（含 MPL-2.0）见 [`LICENSE`](./LICENSE) 与 [`THIRD-PARTY-NOTICES.md`](./THIRD-PARTY-NOTICES.md)。

---

## 1. ElkFlash 能做什么

现代桌面与移动平台（AMD 单/双 CCD 3D V-Cache、Intel 12–15 代 P+E+LP-E 异构大小核）上，游戏 1% Low 帧骤降与微卡顿通常来自后台进程抢占主力核、跨 CCD 缓存迁移以及高频外设中断干扰。ElkFlash 按两个物理隔离版本解决这一问题：

- **ElkFlash Lite（永久免费 · 物理零内核驱动 · 免启动 UAC）**：面向大众竞技玩家。纯用户态 Win32 `CPU Sets` ElkCore 三档调度（`G0 柔光` / `S1 凝锋` / `D2 双擎`）、后台杂务隔离池、110 项写前快照可回滚的系统低延迟调优、0.50ms 时钟守护、两段式低优 Standby 内存净空，以及《无畏契约》《三角洲行动》与《CS2》官方 NVAPI 驱动档案优化。
- **ElkFlash Pro（现阶段免费开放体验 · 硬件极客完整版）**：在包含 Lite 全部能力（可一键无损导入规则与快照）的基础上，解锁 ElkCore 五档调度（新增 `X3 穹顶` 与 `P0 磐阵`）、PresentMon A-B-A 帧时间对比实验室、隔离式硬件子进程（AMD SMU/PBO/CO、Intel 10 个白名单 MSR（其中 6 个可写）、DDR5 时序分析、原生 NVIDIA NVAPI/NVML 显卡超频温控与 45 秒开机熔断）及 BYO-ISO 驱动备份辅助工作台。

<div align="center">
  <img src="assets/lite-home.webp" width="96%" alt="ElkFlash Lite 主界面" />
  <p><sub>ElkFlash Lite：零内核驱动、免 UAC 即开的一键 ElkCore 核心调度与可回滚低延迟工作台</sub></p>
</div>

<div align="center">
  <img src="assets/overview.webp" width="96%" alt="ElkFlash Pro 硬件总览" />
  <p><sub>ElkFlash Pro：硬件总览、分核实时频率/负压监测与可随时启停的隔离硬件子进程</sub></p>
</div>

---

## 2. 风险边界与诚实披露（运行前必读）

1. **当前代码签名状态（未签名）**：当前社区发行版（`ElkFlashLite.exe`、`CoreForge.Host.exe`、`CoreForge.HardwareWorker.exe`、`ElkFlash-Setup-win-x64.exe`）**暂未签署商业 Authenticode 代码签名证书**（Windows SmartScreen 会提示“未知发布者”）。构建流水线已预留 `signtool.exe` / Azure Trusted Signing 接口，启用正式签名后将同步更新本声明。
2. **反作弊政策免责**：ElkFlash 绝不向游戏进程注入 DLL、不 Hook 渲染管线、不读写游戏进程内存，仅调用 Windows 公开用户态调度与官方驱动接口。**但本工具未经任何反作弊厂商（ACE / Vanguard / EAC / BattlEye 等）官方认证或背书**；各厂商策略随时可能变更，使用调度功能的风险由用户自行承担。
3. **硬件超频与固件风险（仅 Pro）**：CPU 负压/功耗墙、显卡超频与 DDR5 时序调整受个体硅片体质与散热限制，可能导致不稳定、蓝屏或无法开机（需 Clear CMOS 恢复）。所有底层写入均需用户主动操作并留存写前快照。
4. **合规原则（零改版系统镜像 / 零公共 KMS）**：ElkFlash **不托管、不分发也不担保任何第三方修改版 Windows 镜像**（Pro 重装辅助仅支持微软官方原版指引与用户自备本地 ISO），且**彻底移除所有公共/自定义 KMS 激活与 `/skms` 路径**（前端系统授权面板仅提供只读 Windows SLC 状态查询与官方激活设置入口；Pro 后端仅保留受永久授权防降级护栏保护的本地诊断与可选正版零售/OEM 密钥接口）。
5. **内部验证范围说明**：当前 `5,079` 项自动化测试与代码复查均为开发团队内部回归验证结果，尚未附带第三方机构审计报告；外人可通过下方 MIT 开源静态 PE 审计脚本、`ProcMon` 与 VirusTotal 独立核验发行包行为。

---

## 3. 10 秒选对版本（Lite vs. Pro）

| 对比维度 | ElkFlash Lite（推荐大多数玩家） | ElkFlash Pro（硬件极客与完整工作台） |
| :--- | :--- | :--- |
| **内核驱动** | **物理零内核驱动**（零 `.sys`、零 `PawnIO`、零 `HardwareWorker`） | 按需使用开源签名驱动 **PawnIO**（绝不含高危 `WinRing0` / `RTCore64`） |
| **启动权限** | `asInvoker`（标准用户直接启动，零开箱 UAC） | `requireAdministrator`（硬件子进程支持顶栏一键停用释放句柄） |
| **ElkCore** | 按「综合 / 帧率最稳」选，或直接选 3 档纯用户态调度（`G0 柔光` / `S1 凝锋` / `D2 双擎`）+ 核心池 | 按「综合 / 帧率最稳」选，或直接选完整 5 档（新增 `X3 穹顶` / `P0 磐阵`）+ MSI 中断绑核 |
| **系统调优** | 110 项声明式安全白名单（见 [`open-specs/`](./open-specs/lite-safe-tweaks-manifest.json)） | 完整 394 项系统调优 + NVIDIA DRS 档案 + PresentMon A-B-A 实验台 |
| **底层超频 / 显卡** | 物理剥离、服务端硬拦截 | AMD SMU/APCB、Intel 10 个白名单 MSR（其中 6 个可写）、原生 NVAPI 显卡超频温控 |
| **价格与许可** | 永久免费 · 专有 EULA（[`LICENSE`](./LICENSE)） | 现阶段免费开放体验 · 专有 EULA（[`LICENSE`](./LICENSE)） |

> **双版同机共存说明**：Lite 与 Pro 的数据目录、计划任务与更新通道独立隔离；双版同开时 Lite 会自动向 Pro 退让 ElkCore 调度权，但因系统调优与驱动配置作用于同一 Windows 环境，日常建议同一时间仅运行其中一个版本。

<div align="center">
  <img src="assets/scheduler.webp" width="96%" alt="ElkCore 视图" />
  <p><sub>ElkCore 与拓扑分配视图：按 CPU 拓扑与游戏画像自动匹配核心域并隔离后台杂务</sub></p>
</div>

---

## 4. 下载 `v2.1.1` 与离线独立校验

> 所有发行包均来自 [GitHub Releases `v2.1.1`](https://github.com/timexingxin/ElkFlash/releases/tag/v2.1.1)，内附 `LICENSE`、`THIRD-PARTY-NOTICES.md`、`SECURITY-AND-TRUST.md`、`SHA256SUMS.txt` 与 `build-provenance.json`。

| 发行资产 | 适用人群 | 大小 | SHA-256 校验值 | 下载直链 |
| :--- | :--- | :--- | :--- | :--- |
| **ElkFlash Lite 零内核驱动版** | 绝大多数竞技玩家（免 UAC） | `74.45 MB` | `fe36bfa32519a88d1f74133e64819af85a154ce50fd4538d60e1150fd5f9d39d` | [`ElkFlashLite-Portable-win-x64.zip`](https://github.com/timexingxin/ElkFlash/releases/download/v2.1.1/ElkFlashLite-Portable-win-x64.zip) |
| **ElkFlash Lite 单文件安装包** | 要开始菜单入口和卸载项（免 UAC） | `143.64 MB` | `39ce4060e0928ba0be3c21e5b49a7b9d534d2a821d2e2760fc6ed2092722720c` | [`ElkFlashLite-Setup-win-x64.exe`](https://github.com/timexingxin/ElkFlash/releases/download/v2.1.1/ElkFlashLite-Setup-win-x64.exe) |
| **ElkFlash Pro 单文件安装包** | 硬件玩家 / 完整工作台 | `196.78 MB` | `5b0cfbc6c8c3ff274290e076b9de938989c30f8a3aca9c7040537bd505216389` | [`ElkFlash-Setup-win-x64.exe`](https://github.com/timexingxin/ElkFlash/releases/download/v2.1.1/ElkFlash-Setup-win-x64.exe) |
| **ElkFlash Pro 绿色免安装版** | U 盘便携 / 免安装体验 | `124.09 MB` | `af92965f068776c8e32545d2bb6a09aa67bd8fa80fa172a475849060a4f30411` | [`ElkFlash-Portable-win-x64.zip`](https://github.com/timexingxin/ElkFlash/releases/download/v2.1.1/ElkFlash-Portable-win-x64.zip) |
| **统一校验清单** | 离线对账 | `386 B` | `3b55d7e5606b308de4e686eab1c1633cea0b2c75d9eb487144d451571feffaa1` | [`SHA256SUMS.txt`](https://github.com/timexingxin/ElkFlash/releases/download/v2.1.1/SHA256SUMS.txt) |
| **ES256 签名清单** | 防篡改验签 | `845 B` | `bbfc72d6abc21756df235556d3b5b0f211a0e7dce84b842e33a1d967fecd26e2` | [`release-manifest.efm1`](https://github.com/timexingxin/ElkFlash/releases/download/v2.1.1/release-manifest.efm1) |

- **ES256 发布清单验签公钥指纹（SPKI SHA-256，`keyId: elkflash-release-2026-v1`）**：`c75d6031a0ecfc9ce52e96fb21d38bdb03aa4906d456d870fad6b623a5468206`（与官网 [`/.well-known/elkflash-release-signing-key.txt`](https://elkflash.com/.well-known/elkflash-release-signing-key.txt) 及 `Verify-ElkFlashTrust.ps1` 内置公钥一致）
- **内嵌第三方签名组件固定 SHA-256（执行前均经 `WinVerifyTrust` 核验）**：
  - `MicrosoftEdgeWebview2Setup.exe`（`CN=Microsoft Corporation`）：`32b9a5803be0d338b20f3faf9bd0932bead82320158c03d3807eddca081494b4`
  - `PawnIO_setup.exe`（**仅 Pro**，`CN=namazso.eu, O=namazso`）：`1f519a22e47187f70a1379a48ca604981c4fcf694f4e65b734aaa74a9fba3032`
  - `IntelMSR.bin`（**仅 Pro**，`PawnIO.Modules 0.2.12`）：`30a5a302283de1e080dfee99e686eca91d7e53e911095cb91a320fb961f1ce12`

### 不运行程序直接执行内容级 PE 静态核验

```powershell
# 纯内存只读审计（零临时文件落盘、零 Assembly.Load）：
# 核对 SHA256SUMS、拦截路径穿越、解析 Lite 包内全部 PE 头 / Bundle / 嵌入式资源与 P/Invoke 导入表，
# 验证 0 内核驱动（Subsystem=NATIVE / ntoskrnl）、0 未授权内嵌 PE、0 内存注入或驱动安装 API。
powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\Verify-ElkFlashTrust.ps1 -ArtifactsDir .
```

---

## 5. 深入技术文档

- [安全架构、权限边界与网络行为披露](./SECURITY-AND-TRUST.md)
- [公开可核验信任证据、代码签名运维手册与商业 IP 边界](./docs/PUBLIC-VERIFICATION-AND-IP-BOUNDARY.md)
- [多平台硬件与反作弊兼容性矩阵](./docs/HARDWARE-COMPATIBILITY-MATRIX.md)
- [PresentMon A-B-A 基准测试协议](./docs/BENCHMARK-AND-BETA-PROTOCOL.md)
- [ElkFlash Lite 110 项透明系统调优规则清单（JSON）](./open-specs/lite-safe-tweaks-manifest.json)
- [双层许可证与免责声明 (`LICENSE`)](./LICENSE) · [第三方开源组件声明 (`THIRD-PARTY-NOTICES.md`)](./THIRD-PARTY-NOTICES.md)
