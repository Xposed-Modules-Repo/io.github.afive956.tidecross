# 汐渡 Tidecross

ColorOS 17 / Android 17 的 LSPosed（libxposed 现代 API）守护插件：守护 Apple Watch 连接，补充 iPhone → OPPO 通知的逐应用放行，显示 iPhone 连接状态与进程守护心跳，复用 OPPO 原生规则拦截 iPhone 骚扰来电，并提供本地通知内容历史、自定义通知大图标包与应用内更新。

> 本项目与 OPPO、Apple、小米及 LSPosed 官方均无关联。自有代码以 GPL-3.0-only 发布。

## 功能

- **Apple Watch 连接守护**：监控 OPPO 健康真实连接状态，断线并等待后调用 OPPO 健康自己的重连入口，最多 8 次，不重启手机、不切蓝牙。
- **Apple Watch 连接实况**：可选原生 Live Updates，真实断开显示「已断开」、重连期间显示「恢复中」，连上后撤回。
- **iPhone 连接状态**：首页顶部卡片显示 iPhone 是否已连接（由 OPPO 互联进程只读读取自身连接状态后上报，超过 60 秒未上报显示待确认）。
- **iPhone 断线自动重连**：iPhone 连接断开后等待 5 秒，调用 OPPO 互联自己的连接入口（`connectByDeviceId`）发起重连，指数退避、最多 8 次，恢复后清零；可在「iPhone」页开关。仅对已验证的宿主版本生效。
- **进程守护**：首页显示 OPPO 健康、OPPO 互联、电话三个守护进程的在线状态与心跳；每 15 秒上报，45 秒无心跳视为未在线；电话进程仅来电时加载。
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
  - `com.oplus.linker`（OPPO 互联/设备互联）——通知补充放行、图标包、iPhone 连接状态、守护心跳
  - `com.android.incallui`（电话）——仅在使用「iPhone 骚扰来电自动挂断」时需要
- 已验证的宿主版本：OPPO 健康 `6.13.4`、OPPO 互联 `17.25.6`、电话（InCallUI）`17.8.15`；其他版本会自动跳过 Hook 并在「模块适配」提示。
- 已验证机型：OPPO Find X10 Pro Max（ColorOS 17.0.2.301，Android 17 / API 37，LSPosed 2.2.3）；其他机型未验证。

## 权限说明

应用声明四项权限：

- `POST_NOTIFICATIONS`：本地通知与测试通知。
- `POST_PROMOTED_NOTIFICATIONS`：Apple Watch 连接实况（流体云）显示。
- `INTERNET`：在开启「联网补全应用名称」时查询 Apple 公共接口；手动检查更新；应用内下载更新。仅 HTTPS、禁用明文流量，无统计 SDK、无内置账号、无自有转发服务。
- `REQUEST_INSTALL_PACKAGES`：仅用于应用内更新把已校验的 APK 交给系统安装确认，不会静默安装。

通知内容历史另需用户显式授予通知使用权；图标包只写入应用私有目录。应用不申请读取全部应用、蓝牙、存储、短信、通讯录、通话记录、电话状态或 Root 权限，不包含常驻前台服务。

## 安装

1. 从本仓库的 Release 下载 `Tidecross-v1.2.7.apk` 并安装（项目签名；v1.2.7 起包名为 `io.github.afive956.tidecross`，旧版 `org.oppobridge.diagnostic` 不能覆盖升级，请先卸载旧版再安装，旧数据不迁移）。
2. 在 LSPosed 中启用「汐渡」，作用域勾选 OPPO 健康与 OPPO 互联；需要来电保护时再勾选电话。
3. 打开汐渡，按首页提示与设置页「模块适配」确认状态，按需开启各功能。

## 包名变更

v1.2.7 起应用包名为 `io.github.afive956.tidecross`（v1.2.6 及以前为 `org.oppobridge.diagnostic`）。旧版用户请先卸载旧版，再安装 v1.2.7；旧版的本机设置与记录不会迁移，需在 LSPosed 中重新勾选作用域。

## 链接

- 源码、问题反馈与完整说明：https://github.com/afive956/Tidecross
- 正式发布与更新日志：https://github.com/afive956/Tidecross/releases
- 许可证：GPL-3.0-only
