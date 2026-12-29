<p align="center">
  <img src="./assets/logo.svg" width="96" height="96" alt="SignalDesk Lite Logo" />
</p>

<h1 align="center">SignalDesk Lite</h1>

<p align="center">
  <strong>多账号独立代理 · 原生协议桌面工作台（macOS &amp; Windows 官方下载与更新中心）</strong>
</p>

<p align="center">
  <a href="https://github.com/qh702/signaldesk-releases/releases/latest"><img src="https://img.shields.io/badge/Latest_Release-v1.2.0-2563eb?style=flat-square" alt="Latest Release v1.2.0" /></a>
  <a href="https://qh702.github.io/signaldesk-releases/"><img src="https://img.shields.io/badge/Official_Website-Download_Page-10b981?style=flat-square" alt="Official Download Page" /></a>
  <img src="https://img.shields.io/badge/Windows-10_%2F_11_(64--bit)-0078d4?style=flat-square" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/macOS-Apple_Silicon_%7C_Intel-111827?style=flat-square" alt="macOS Apple Silicon | Intel" />
  <img src="https://img.shields.io/badge/Integrity-SHA--256_%26_Ed25519_Verified-6366f1?style=flat-square" alt="SHA-256 Verified" />
</p>

<p align="center">
  <a href="https://qh702.github.io/signaldesk-releases/">🌐 官方下载落地页</a> ·
  <a href="#-官方安装包下载">📥 安装包下载</a> ·
  <a href="#-核心特性">✨ 核心特性</a> ·
  <a href="#-安装与指纹核验说明">🔐 安装与指纹核验</a> ·
  <a href="#-快速上手教程4-步闭环">📖 使用教程</a> ·
  <a href="#-在线自动升级说明">⬆️ 自动升级</a>
</p>

---

## 📖 产品简介

**SignalDesk Lite** 是面向单机桌面环境打造的 **Signal 原生协议多账号收发与批量触达工作台**。

基于高性能原生 Rust 协议引擎与本地 SQLite WAL 高并发队列，无需部署繁重的多容器后端或高内存虚拟机，即可在 **1 台电脑、1 个轻量原生客户端** 内稳定管理海量账号：
- **严格「一号一IP」独立代理隔离**：每个账号拥有完全独立的代理网络通道（支持 HTTP / HTTPS / SOCKS5 及动态住宅会话轮换）；
- **四线程物理隔离 · 零阻塞实时收发**：后台多路并发注册与大批量群发同时运行时，聊天窗口收发文字、高清照片与表情包贴纸依然 **`0ms` 瞬时响应**，绝不卡顿；
- **内置硬件级监控与指纹安全热更**：实时展示本机 CPU、GPU 硬件加速、内存与数据库延迟，支持客户端内进度条在线升级与 `SHA-256` 防篡改指纹核验。

---

## 📥 官方安装包下载

您可以访问自动识别操作系统的 [**🌐 官方下载落地页 (`https://qh702.github.io/signaldesk-releases/`)**](https://qh702.github.io/signaldesk-releases/)，或在下方表格及 [**GitHub Releases**](https://github.com/qh702/signaldesk-releases/releases) 直接下载对应安装包：

| 操作系统 | 适用架构 | 安装包下载链接 | 安装特性说明 |
| :--- | :--- | :--- | :--- |
| **Windows 桌面版** | Windows 10 / 11 (`64-bit x64`) | [**下载 Windows 安装包 (`.exe`)**](https://github.com/qh702/signaldesk-releases/releases/latest) | 简体中文安装向导，**支持点击「浏览…」自由选择任意自定义安装目录**（如 `D:\SignalDesk`），自带安装进度条与桌面快捷方式。 |
| **macOS (M 系列芯片)** | Apple Silicon (`M1 / M2 / M3 / M4`) | [**下载 macOS Apple Silicon (`.dmg`)**](https://github.com/qh702/signaldesk-releases/releases/latest) | 原生 `arm64` 架构流畅运行，打开 `.dmg` 拖入 `Applications` 或自定义目录即可。 |
| **macOS (Intel 芯片)** | Intel Mac (`x86_64`) | [**下载 macOS Intel (`.dmg`)**](https://github.com/qh702/signaldesk-releases/releases/latest) | 原生适配 Intel 处理器 Mac（macOS 11.0 及以上版本）。 |
| **指纹与更新清单** | 全平台通用 | [**查看 `SHA256SUMS.txt` 指纹清单**](https://github.com/qh702/signaldesk-releases/releases/latest) | 官方发布的全部安装包 `SHA-256` 校验值与客户端在线升级清单 `latest.json`。 |

---

## ✨ 核心特性

| 功能模块 | 能力亮点 |
| :--- | :--- |
| **💬 零阻塞三栏聊天工作台** | 左侧账号池（支持搜索、增删改查、扫码关联与批量操作）、中间会话流、右侧实时聊天窗；支持**文字、高清图片（直接 `Ctrl+V` / `⌘V` 粘贴截图或上传）、文件附件、快捷表情选择 (`😊`) 以及 Signal 原生表情包贴纸 (`Sticker`) 与点赞回应 (`Reaction`)** 实时回显；发信/发图 `0ms` 即刻上屏并实时显示 `发送中…` → `✓✓ 发送成功` / `↻ 点击重发`。 |
| **📨 标准 CSV 批量发送** | 支持拖拽导入标准 `country_code, phone, name` CSV 名单（内置模板一键下载）与手动添加目标号码；支持 `{name}`、`{phone}` 动态话术变量、多账号自动轮询发送、428 人机验证自动解票、按最大重试次数自动退避重发，以及列表单选/全选批量删除。 |
| **👤 多路并发批量注册** | 支持自由接入主流打码平台与全球接码平台；支持**多路并行注册**，遇到超时未来码自动向接码平台退号退款、自动轮换动态代理新出口 IP 并按设定重试次数自动重跑；新号激活后**自动从资料池同步昵称与头像**并立即上线收信。 |
| **📊 本机硬件与并发监控** | `系统设置 -> 本机监控` 每 2 秒实时检测本机 **CPU 占用、GPU 型号与硬件加速状态（DirectX / Metal）、内存占比与本地数据库延迟**，直观判断电脑负载并支持一键应用推荐并发参数。 |
| **🔐 一机一码设备绑定安全登录** | 客户端与本机物理硬件 MAC 地址加密绑定，凭管理员下发的专属设备授权码一键激活进入工作台，保障企业团队账号资产与作业安全。 |

---

## 🔐 安装与指纹核验说明

### 1. Windows 自定义目录安装步骤
1. 下载 `SignalDesk-Lite-Setup_x.y.z_x64.exe` 双击运行；
2. 在简体中文安装向导中选择安装范围，点击 **「浏览…」** 可自由指定任意磁盘安装路径（例如 `D:\Apps\SignalDesk Lite`）；
3. 点击 **「安装」**，等待进度条释放完成后即可从桌面快捷方式或开始菜单启动。

### 2. macOS 安装与首次打开提示处理
1. 下载对应芯片架构的 `.dmg` 安装镜像，双击打开后将 **`SignalDesk Lite.app`** 拖入 `Applications`（应用程序）文件夹；
2. 若 macOS 首次启动提示「无法打开或无法验证开发者」，请打开系统「终端（Terminal）」执行以下一行命令放行即可正常打开：
   ```bash
   xattr -cr "/Applications/SignalDesk Lite.app"
   ```

### 3. 安装包 `SHA-256` 防篡改指纹校验
下载安装包后，可在终端或 PowerShell 计算文件指纹，与 Release 页面公布的 `SHA256SUMS.txt` 或官方落地页指纹比对：

```bash
# macOS / Linux 终端校验：
shasum -a 256 SignalDesk-Lite_*.dmg

# Windows PowerShell 校验：
Get-FileHash .\SignalDesk-Lite-Setup_*_x64.exe -Algorithm SHA256
```

---

## 📖 快速上手教程（4 步闭环）

### 第一步：复制本机 MAC 地址激活登录
1. 首次打开 `SignalDesk Lite`，登录卡片会自动读取并显示当前电脑的 **本机 MAC 地址**；
2. 点击 **「复制 MAC」** 发送给您的团队管理员获取本机专属 `SD1-...` 授权密钥；
3. 将管理员下发的授权密钥粘贴至输入框，点击 **「进入工作台」** 完成激活（激活状态自动持久保存）。

### 第二步：配置代理、打码、接码与注册资料池
1. 点击工作台左下角 **SignalDesk 品牌标志** → 打开 **「系统设置」**：
   - **资源配置**：填入代理服务器（支持 `{sess}` 动态会话占位符）、打码通道与接码平台密钥，可点击「测速 / 查余额」即时验证连通性；
   - **注册资料**：批量粘贴注册昵称池（一行一个）并上传多张注册头像图片，新注册账号将自动轮流分配应用；
   - **本机监控**：查看当前电脑 CPU / GPU / 内存负载，按需调整「批量发送并发数」、「批量注册并发数」与「失败最大重试次数」（或点击「应用推荐并发」）。

### 第三步：多路并发批量注册新账号
1. 点击左侧菜单 **「批量注册」** → 点击右上角 **「新建注册」**；
2. 选择注册数量、接码通道与代理池后点击启动；
3. 系统按设定的并发路数自动并行完成取号、人机验证、短信接码与资料头像上传（单次失败自动退号换 IP 重试），注册成功的账号会自动进入在线收信状态。

### 第四步：CSV 批量群发与实时聊天回复
1. **批量群发**：进入 **「批量发送」** → 点击 **「批量导入」** 拖入 CSV 客户名单（或手动添加手机号）→ 点击 **「开始发送」** 编写话术并勾选本地发送账号提交；
2. **实时聊天**：进入 **「消息收发」** → 左侧点选账号、中间选择联系人会话，即可实时发送文字、粘贴截图发照片或发送表情符号，所有来信、图片与表情包贴纸均毫秒级自动弹出。

---

## ⬆️ 在线自动升级说明

`SignalDesk Lite` 内置安全在线升级引擎：
- **自动检测与手动检查**：客户端启动时自动后台检查新版本，也可随时在 `左下角菜单 -> 系统设置 -> 版本与在线升级` 点击 **「检查更新」**；
- **可选更新与强制更新**：
  - **普通推荐更新**：弹窗展示新版本号与更新日志，可选择立即升级或「暂不更新」；
  - **重要强制更新**：当新版本包含关键协议升级时将弹出锁定升级提示，一键确认即可升级；
- **可视化下载进度与指纹核验**：升级窗口实时显示下载百分比进度条、已下载体积与实时网速，下载完成后客户端自动执行 **`SHA-256` 包指纹 + 数字签名防篡改校验**，校验通过后自动拉起安装替换并重启进入新版本（本地所有账号、密钥库与聊天记录完整保留）。
