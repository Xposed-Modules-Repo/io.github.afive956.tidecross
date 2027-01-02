# 汐渡 Tidecross

ColorOS 17 / Android 17 的 LSPosed（libxposed 现代 API）守护插件：守护 Apple Watch 连接，无人值守自动重连 iPhone，可选 Root 守护与进程守护，补充 iPhone → OPPO 通知的逐应用放行，复用 OPPO 原生规则拦截 iPhone 骚扰来电，并提供连接记录、本地通知内容历史、自定义通知大图标包与应用内更新。

> 本项目与 OPPO、Apple、小米及 LSPosed 官方均无关联。自有代码以 GPL-3.0-only 发布。

## 功能

- **Apple Watch 连接守护**：监控 OPPO 健康真实连接状态，断线并等待后调用 OPPO 健康自己的重连入口，最多 8 次，不重启手机、不切蓝牙。
- **Apple Watch 连接实况**：可选原生 Live Updates，真实断开显示「已断开」、重连期间显示「恢复中」，连上后撤回。
- **iPhone 连接状态**：首页顶部综合卡片同时显示 Apple Watch 与 iPhone 的连接状态、最近上报时间、重试进度与自动重连；iPhone 状态由 OPPO 互联进程只读读取自身连接状态后上报，超过 60 秒未上报显示待确认，每秒刷新。
- **iPhone 无人值守自动重连**：iPhone 连接断开后等待 5 秒，调用 OPPO 互联自己的连接入口（`connectByDeviceId`）发起重连，指数退避并持续到恢复或关闭；结果通过持久队列异步补投，不依赖汐渡 App 常驻。可在「iPhone」页或首页开关，仅对已验证的宿主版本生效。
- **Root 守护（可选）**：KernelSU/Magisk 授权的 root 脚本每 60 秒检查 OPPO 健康、OPPO 互联进程与模块状态更新；进程消失或超过 5 分钟没有状态更新才恢复，通话中延后；不重启手机、不切换蓝牙、不清除数据，无常驻 Java、无 WakeLock。默认关闭。
- **iPhone 连接记录**：在「iPhone」页以默认折叠的可展开列表展示最近的断联、重连与重连尝试，首页最近动态同步显示，仅存本机。
- **进程守护**：首页显示 OPPO 健康、OPPO 互联、电话三个守护进程的状态；每 15 秒自动更新一次，超过 45 秒没有更新视为未在线；电话进程在来电时启动。
- **iPhone → OPPO 通知补充放行**：OPPO 互联官方在 iPhone → OPPO 方向只提供常用应用加“其他应用”总开关，汐渡提供可选的逐应用补充放行与本地处理记录；官方开关仍优先，OPPO → iPhone 通知完全由 OPPO 互联官方控制，汐渡不介入。
- **iPhone 骚扰来电自动挂断（实验性）**：复用 OPPO 电话已显示的号码标记与系统骚扰拦截规则，只对命中的 iPhone 来电生效，不新建号码库、不上传号码；默认关闭，需 LSPosed「电话」作用域。
- **本地通知内容历史（默认关闭）**：最多 300 条 / 30 天，先遮挡手机号、证件/银行卡号和验证码数字；支持关键词与时间范围筛选；不上传、不导出。
- **自定义通知大图标包（可选）**：ZIP 内按 iPhone 应用 Bundle ID 命名图片，支持 PNG/JPG/WebP，只保存在本机；只替换通知大图标。
- **应用名称显示**：优先使用 OPPO 互联原生名称，缺失时可选择联网向 Apple 公共接口补全（只发送缺少名称的 Bundle ID，可关闭）。
- **应用内更新与国内镜像**：手动检查更新后可在应用内下载（优先国内镜像、回退 GitHub 官方），校验包名、签名证书与 SHA-256 后交由系统安装确认，不会自动检查或静默安装。
- **界面**：紧凑四页布局、跟随系统/浅色/深色主题、跟随系统/简体中文/English、统一的圆角弹窗与二级指南页。

## 环境与作用域

- 需要已 Root 并启用支持 libxposed API 101 的 LSPosed；设备为 ColorOS 17 / Android 17（Android 14 / API 34 及以上可安装）。
- LSPosed 作用域：
  - `com.heytap.health`（OPPO 健康）——手表守护与状态上报
  - `com.oplus.linker`（OPPO 互联/设备互联）——通知补充放行、图标包、iPhone 连接状态、守护状态更新
  - `com.android.incallui`（电话）——仅在使用「iPhone 骚扰来电自动挂断」时需要
- 已验证的宿主版本：OPPO 健康 `6.13.4`、OPPO 互联 `17.25.6`、电话（InCallUI）`17.8.15`；其他版本会自动跳过 Hook 并在「模块适配」提示。
- 已验证机型：OPPO Find X10 Pro Max（ColorOS 17.0.2.301，Android 17 / API 37，LSPosed 2.2.3）；其他机型未验证。

## 权限说明

应用声明五项权限：

- `POST_NOTIFICATIONS`：本地通知与测试通知。
- `POST_PROMOTED_NOTIFICATIONS`：Apple Watch 连接实况（流体云）显示。
- `INTERNET`：在开启「联网补全应用名称」时查询 Apple 公共接口；手动检查更新；应用内下载更新。仅 HTTPS、禁用明文流量，无统计 SDK、无内置账号、无自有转发服务。
- `REQUEST_INSTALL_PACKAGES`：仅用于应用内更新把已校验的 APK 交给系统安装确认，不会静默安装。
- `RECEIVE_BOOT_COMPLETED`：仅在用户开启 Root 守护后，用于开机或应用更新后恢复守护脚本。

通知内容历史另需用户显式授予通知使用权；图标包只写入应用私有目录。应用不申请读取全部应用、蓝牙、存储、短信、通讯录、通话记录或电话状态权限，不包含常驻前台服务。Root 守护仅在用户显式开启后，通过 KernelSU/Magisk 授权调用 `su` 运行本地脚本，且只管理 OPPO 健康与 OPPO 互联进程。

## 保活与后台说明

汐渡的自动挂断、手表守护、iPhone 自动重连和通知补充放行在厂商进程内执行，通常不需要汐渡 App 常驻；iPhone 连接记录由持久队列在 App 恢复后补投。Apple Watch 连接记录/连接实况、iPhone 连接状态、通知处理记录与图标包查询仍需状态上报进入汐渡进程，应允许汐渡自启动/后台运行。

可选 Root 守护（默认关闭）是独立 root shell 脚本，开启并授权后每 60 秒检查 OPPO 健康、OPPO 互联进程与模块状态更新；它不是常驻 Java 服务或前台服务，没有 WakeLock，也不要求汐渡界面保持打开，但不要强行停止汐渡，强停可能终止守护。它不能替代 OPPO 健康/互联的后台权限，只在进程消失或心跳超过 5 分钟时兜底，通话中延后，连续恢复失败 3 次暂停 30 分钟。开机/应用更新后的恢复依赖 BootReceiver；强行停止汐渡可能终止守护或阻止 BootReceiver 恢复，禁止其自启动同样可能阻止恢复。进程被杀自动拉起、心跳超时强重启和 BootReceiver / 重启恢复尚未真机端到端验证。

## 安装

1. 从本仓库的 Release 下载 `Tidecross-v1.3.0.apk` 并安装（项目签名；v1.2.7 起包名为 `io.github.afive956.tidecross`，旧版 `org.oppobridge.diagnostic` 不能覆盖升级，请先卸载旧版再安装，旧数据不迁移）。如果当前是 v1.2.7 或 v1.2.8，应用内“安装更新”会提示无法启动安装，请从这个 Release 手动安装一次 v1.2.9；之后可继续使用应用内更新。
2. 在 LSPosed 中启用「汐渡」，作用域勾选 OPPO 健康与 OPPO 互联；需要来电保护时再勾选电话。
3. 打开汐渡，按首页提示与设置页「模块适配」确认状态，按需开启各功能。

## 包名变更

v1.2.7 起应用包名为 `io.github.afive956.tidecross`（v1.2.6 及以前为 `org.oppobridge.diagnostic`）。旧版用户请先卸载旧版，再安装 v1.2.7；旧版的本机设置与记录不会迁移，需在 LSPosed 中重新勾选作用域。

## 链接

- 源码、问题反馈与完整说明：https://github.com/afive956/Tidecross
- 正式发布与更新日志：https://github.com/afive956/Tidecross/releases
- 许可证：GPL-3.0-only
