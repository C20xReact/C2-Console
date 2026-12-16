# C2 Console（Windows 原生控制台）

面向 Windows 的 C2 控制台，从零构建的完整作战体系：会话管理、内网横向、证据归档、报告输出、移动端投放。

界面为浅色毛玻璃风格，无深色模式；壁纸层可替换。

> 每个页面的详细操作说明见 **[Operation.md](Operation.md)**。

---

## 功能

### 会话与载荷

- **客户端列表**：系统架构图标、连接地址 / 被控内网 IP / 公网 IP / 回联地址 分列展示，归属地与 ISP 一键采集，分组自动归档
- **载荷生成**：Go（原生，支持 Windows / Linux / macOS / Android 等交叉编译）、C#（.NET 宿主）、Python（stager 脚本）三种语言
- **免杀与伪装**：garble 混淆、UPX 加壳、GUI 子系统改写（无控制台窗口）、.NET 宿主伪装（图标 + 界面 + 无 UAC 清单）
- **Android APK**：内置壳工程，把 Go 载荷以 `lib/<abi>/libc2.so` 形式打包，zipalign + 自签证书重签，产出可直接安装的 APK
- **批量操作**：多选会话批量执行命令、批量断开/删除、批量设置分组备注

### 内网与横向

- **监听中心**：可视化增删会话上的端口转发（`listen --on/--off`），聚合展示所有监听端口与服务端监听状态
- **会话拓扑**：面板 → 会话 → 监听端口的分层图，按「源端口 = 对方监听端口」推断中继链路
- **持久化中心**：计划任务 / 注册表 Run / Windows 服务 / 启动目录 / cron / systemd / rc.local 一键安装与卸载，操作全程落库

### 取证与归档

- **战利品库**：截图、上传文件、凭据记录、文本结果统一索引（SQLite），支持类型筛选、关键词搜索、缩略图预览、标签、下载、删除
- **凭据收割**：WiFi 明文密码、cmdkey 保存凭据、RDP 目标、本地/域账号、浏览器登录库、Linux 账号与 sudo、SSH 私钥、环境变量敏感键
- **键盘记录**：目标端轮询式按键捕获，日志按需拉取（拉取即清空），产物可直接入库
- **任务报告**：会话信息 + 截图 + 凭据正文 + 证据清单，导出单文件 Markdown 或 PDF（Edge headless 渲染，截图 base64 内联）

### 远程控制

- **交互终端**：基于 ttyd 的真终端
- **文件管理**：目录树 + 列表双视图，右键菜单（下载/上传/重命名/删除/权限/执行）、目录打包 zip 下载
- **实时画面**：屏幕与摄像头都以 MJPEG 流经 SSH 通道转发，浏览器原生播放；目标端捕获窗口离屏隐藏，无弹窗
- **进程 / 内存执行 / 服务安装 / 代理 / 屏幕 / 摄像头 / 相册 / 监控墙 / 浏览器数据**

### 仪表台

- 在线客户端、内网 IP、公网 IP、实时流量（折线图）、系统资源（CPU / 内存 / 磁盘三环）
- 运行概览：载荷数、常用文件、日志量、rssh 连接、运行时长、内存占用

### 日志与维护

- **日志监测**：业务日志（flask.log）与服务日志（waitress），支持时间范围 / 级别 / 来源 / 关键词筛选、分页、原始文本查看、下载
- **日志删除按钮**：侧栏日志项与日志页右上角各有垃圾桶按钮，一键清空日志并清理缓存、生成产物（后台执行）
- **Android 远控**：设备列表、标签、脚本库、事件流、批量广播（默认推送端口 9091）

---

## 技术架构

```
nginx :8888  ──  HTTPS 统一入口
   ├── /panel/*      →  Flask + waitress (127.0.0.1:5000)
   ├── /media/*       →  壁纸与静态素材
   └── 实时画面        →  MJPEG 流代理（关闭缓冲）

channel server :3232  ──  被控端 SSH 反向通道（Go 自研实现）
   ├── 会话注册 / 命令执行 / SFTP
   ├── 端口转发（listen --on）
   └── 客户端编译（link 命令调用 go build）

redis :6379  ──  会话状态与元数据
ttyd :7681/7682  ──  交互终端
```

| 层 | 选型 |
| --- | --- |
| 后端 | Python 3 / Flask / waitress |
| 会话通道 | 自研 SSH 反向通道（Go） |
| 缓存 | Redis |
| 前端 | 原生 JS + jQuery + Tabler CSS（无构建步骤） |
| 样式 | 自研 `console-v2.css` 单一入口 + 毛玻璃皮肤层 |
| 打包 | Go 交叉编译 / .NET（csc）/ Android SDK（aapt2 + d8 + apksigner） |

---

## 目录结构

```
c2-console/
├─ flask/                  面板后端
│  ├─ views/               路由（会话、载荷、战利品、监听、凭据…）
│  ├─ module/              业务逻辑与工具封装
│  │  ├─ helpers/          运行时编译的 C# 小工具（抓屏 / 抓拍 / 键盘记录）
│  │  ├─ compile*.py       载荷生成与产物校验
│  │  ├─ apk_builder.py    APK 打包
│  │  └─ loot_store.py     战利品索引
│  ├─ templates/           29 个页面模板
│  └─ run_server.py        waitress 入口
├─ static/
│  ├─ css/                 console-v2.css（布局）/ global-background.css（背景与毛玻璃层）
│  ├─ js/func/             页面脚本 + panel_drawer.js（侧栏与抽屉）
│  └─ import/icons/        图标与字体资源
├─ rssh/                   通道服务端与客户端（二进制单独部署）
├─ android/agent/          Android agent 原生工程
├─ tools/
│  ├─ apk_shell/           APK 壳工程（Java 源码）
│  ├─ garble_cache/        预置已打补丁的 Go linker（保证混淆不依赖 Git）
│  ├─ install_deps.ps1     依赖安装（install.cmd 调用）
│  ├─ start_all.ps1        启动逻辑（start.cmd 调用）
│  ├─ rebuild_rssh.ps1     离线重铸通道服务
│  ├─ restart_panel.ps1    面板重启
│  ├─ restart_rssh.ps1     通道服务重启
│  └─ strip_comments.py    批量注释清理
├─ docs/                   外部资源归档与说明
├─ install.cmd             一键安装依赖
├─ start.cmd               一键启动（redis + rssh + flask + ttyd + nginx）
├─ stop.cmd                停止全部
├─ requirements.txt        Python 依赖
├─ Operation.md            操作手册（每个功能怎么用）
└─ README.md
```

运行期数据全部落在项目内 `volume/`（已加入 `.gitignore`），包括日志、缓存、载荷产物、密钥、数据库、临时文件。

---

## 快速开始

### 依赖

**一键安装（推荐）**

双击项目根目录的 `install.cmd`，或在终端执行：

```bat
install.cmd
```

也可以直接调用底层脚本并跳过不需要的项：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File tools\install_deps.ps1 -SkipAndroid
```

脚本会检查并自动补齐：Python（缺失时自动下载嵌入式 3.10.11）、pip 与 requirements.txt、Go 1.20.14、garble v0.10.1、UPX、Redis、nginx、终端服务、通道服务（rssh）、JDK、Android SDK。支持 `-SkipPython` / `-SkipGo` / `-SkipJava` / `-SkipAndroid` / `-SkipServices`。

编译（含 garble 混淆）不依赖 Git：预置的 linker 缓存位于 `tools\garble_cache\`，启动脚本会自动复制到项目缓存并设置 `GARBLE_CACHE`。首次安装工具链需要联网；已经下载过的组件会跳过。

**Python 依赖**

```bash
python -m pip install -r requirements.txt
```

或使用项目内置解释器（需先装 pip，脚本会自动通过 get-pip.py 引导）：

```bash
bin\python\python.exe -m pip install -r requirements.txt
```

**外部工具**

| 组件 | 用途 | 放置位置 |
| --- | --- | --- |
| Python 3.10+ | 面板后端 | `bin\python\` 或系统 Python |
| Go 1.20.x | 编译载荷（与其他 Go 版本不兼容） | `bin\go\` |
| garble v0.10.x | Go 载荷混淆 | `bin\garble\` |
| UPX | 载荷压缩 | `bin\upx\` |
| Git | **完全不需要**：`-buildvcs=false` 禁用 VCS 探测，`GOPROXY=off` 关闭 `,direct` 的 git clone 回退，依赖走 `rssh/vendor` | — |
| JDK 17+ | 生成 APK 时签名 | 系统或 `JAVA_HOME` |
| .NET Framework 4.x（`csc.exe`） | C# 伪装宿主 / 抓屏小工具 | Windows 自带 |
| nginx | HTTPS 统一入口 | `bin\nginx\` |
| redis | 会话数据存储 | `bin\redis\` |
| 通道服务端 | 会话通道 | `rssh\bin\server.exe` |
| ttyd | 交互终端 | `bin\term\term.exe` |
| Android SDK（可选） | 生成 APK | `bin\android-sdk\bt\`、`bin\android-sdk\pf\` |

> 不需要编译 APK 时，JDK 与 Android SDK 可以不装；不需要 C# 伪装时，可忽略 `csc.exe`（Windows 10/11 默认自带）。
> Go 编译默认 `CGO_ENABLED=0`，不需要 C 编译器。

### 启动

```bat
start.cmd
```

首次运行会生成 `.env`（面板账号、redis 密码、盐值、端口）与自签 TLS 证书，然后依次拉起：

```
redis → rssh → flask → ttyd ×2 → nginx
```

访问 `https://<面板IP>:8888/`，会自动跳到登录页。

停止：`stop.cmd`。仅重启面板：`tools\restart_panel.ps1`。

### 关键配置（`.env`）

| 键 | 说明 |
| --- | --- |
| `SS_USER` / `SS_PWD` | 面板登录账号 |
| `SS_REDIS_PASSWORD` | redis 密码 |
| `SS_RSSH_PORT` | 被控端回连端口（默认 3232） |
| `SS_EXTERNAL_ADDRESS` | 回连地址；默认 `auto`，每次启动自动探测，不固定 |
| `SS_PANEL_PORT` | nginx HTTPS 端口（默认 8888） |

环境变量开关：`SS_CONSOLE_V2=0` 关闭新版布局层，`SS_BG_MEDIA=0` 关闭壁纸层。

---

## 重铸通道服务（不依赖 Git / 不联网）

`rssh/bin/server.exe` 负责在线生成载荷，重铸它**既不需要装 Git，也不需要网络**：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File tools\rebuild_rssh.ps1
# 重铸后顺带重启通道服务：
powershell -NoProfile -ExecutionPolicy Bypass -File tools\rebuild_rssh.ps1 -Start
```

原理（三处 git 依赖已全部切断）：

| 原本依赖 | 现在的处理 |
| --- | --- |
| 上游 `buildmanager.go` 用 `exec.Command("git", "describe", "--tags")` 取版本号 | 版本改为 `internal.Version + "_guess"`，源码中不再调用 git |
| Go 1.18+ 默认探测 `.git` 目录并嵌入 VCS 信息 | 编译参数固定带 `-buildvcs=false` |
| `GOPROXY=https://goproxy.cn,direct` 在代理未命中时回退 `git clone` | 改为 `GOPROXY=off` + `GOSUMDB=off` + `GOMODCACHE` 指向项目内 |
| 依赖落在 `C:\Users\<用户>\go\pkg\mod`，换机器即失效 | `rssh/vendor/`（15 MB，约 1200 个文件）随项目分发，编译固定 `-mod=vendor` |

关键实现点：

- `rssh/internal/server/webserver/buildmanager.go` 把 `-mod=vendor -buildvcs=false` 写进 `buildArguments`，并在 `cmd.Env` 中**主动剔除**从父进程继承的 `GOFLAGS` / `GOPROXY` / `GOSUMDB` / `GOWORK` / `GOTOOLCHAIN` 等变量后重新注入离线值——即使 `server.exe` 被单独双击启动（不经过 `start_all.ps1`），编译依然离线可用。
- `tools/start_all.ps1`、`restart_rssh.ps1`、`restart_panel.ps1` 统一 `GOPROXY=off`；`install_deps.ps1` 只在**首次安装 garble** 时走 HTTPS 代理（已去掉 `,direct`）。
- `.gitignore` 放行 `!rssh/vendor/**`，保证离线依赖能随源码一起分发。

验证方式（PATH 中移除 git、`GOPROXY=off`、全新 GOCACHE）：`windows/amd64`、`windows/386`、`linux/amd64`、`linux/arm64`、`android/arm64`、`darwin/arm64` 六架构 + garble 混淆全部编译通过；`cwd = rssh/bin`（服务真实工作目录）交叉编译亦通过。

> 若 `rssh/vendor` 缺失，脚本会明确报错并提示在有网环境执行一次 `cd rssh; ..\bin\go\bin\go.exe mod vendor`（这一步同样不需要 git）。

---

## 载荷生成要点

- **回联地址**必须填面板可达地址（生成页会按在线会话网段自动推荐），填 `127.0.0.1` 会导致目标机永远不上线
- **Go 交叉编译**依赖 `bin\go` 保持 1.20.x：本项目内置的 gvisor 依赖与 Go 1.22+ 不兼容，会报 `undefined: goready`
- **garble 版本**需与 Go 匹配：v0.11+ 要求 Go 1.21+，本项目配 Go 1.20 时使用 v0.10.1
- **产物校验**：生成后自动检查文件存在性、体积与文件头魔数，被安全软件隔离会明确报错，而不是"假成功"
- **Android**：
  - 直接生成的 `.elf` 是 Linux/ARM 可执行文件，需 Termux 或 `adb shell` 运行
  - 需要安装包时用「生成 APK」——载荷以 `lib/arm64-v8a/libc2.so` 形式随包安装，规避 Android 10+ 对应用私有目录的 noexec 限制

---

## 已知限制

- 仅支持 Windows 宿主（依赖 .NET / WMI / PowerShell 采集系统信息）
- Android APK 产出为 arm64 / arm 两种 ABI
- 程序伪装（.NET 宿主）在未安装 .NET Framework 4.x 的老系统上无法启动，目标不确定时建议关闭伪装
- 实时画面依赖浏览器对 `multipart/x-mixed-replace` 的支持（Chromium / Firefox 均可，Safari 需要额外处理）
- 部分功能需要目标端具备 PowerShell（Windows）或 curl（Linux）才能采集网络信息

---

## 免责声明

本项目仅用于**自有资产**的安全测试、红队演练与教学研究。使用者需自行确保对目标系统具备合法授权，并遵守所在地区的法律法规。作者不对任何滥用行为承担责任。
