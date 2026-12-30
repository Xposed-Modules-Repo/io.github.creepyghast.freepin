# FreePin · 小窗解限

解除小米澎湃 OS 4 的小窗黑名单和尺寸限制，普通或迷你小窗贴边时保持前台，并阻止小米 Greeze 冻结对应应用。拉回或关闭最后一个贴边窗口后，恢复该应用原有的冻结策略。

[下载 APK](https://github.com/CREEPYGHAST/FreePin/releases/latest) · [问题反馈](https://github.com/CREEPYGHAST/FreePin/issues) · [源代码](https://github.com/CREEPYGHAST/FreePin)

| 项目 | 要求或状态 |
| --- | --- |
| 适配固件 | Xiaomi popsicle · OS4.0.8.0.XPBCNXM · Android 17（SDK 37） |
| 框架 | 支持现代 libxposed API 102 和系统框架注入的 LSPosed |
| 应用 ID | `io.github.creepyghast.freepin` |
| 验证范围 | 已核对目标固件 DEX 并通过主机模拟测试，尚未完成真机验证 |

> 如已安装早期本地版 `dev.popsicle.freepin`，请先在 LSPosed 中停用并卸载该版本。两个包名无法覆盖安装，避免同时启用。

## 安装和启用

1. 确认手机的 LSPosed 实现支持现代 API 102，且能注入系统框架。若正在使用 ForegroundPin 或其他模块的同类小窗功能，建议先停用重复功能，便于判断效果。
2. 从 [GitHub Releases](https://github.com/CREEPYGHAST/FreePin/releases/latest) 下载并安装签名 APK。模块没有桌面图标和独立设置页，不需要另授 Root、悬浮窗或无障碍权限。
3. 在 LSPosed 中启用「小窗解限 · FreePin」，使用下表的推荐作用域。无需勾选想开小窗的普通应用。
4. **完整重启手机。** 系统框架在开机时加载模块。只重启桌面或系统界面无法重新加载系统框架中的逻辑。

| LSPosed 中的项目 | 作用域标识 | 作用 |
| --- | --- | --- |
| 系统框架（System Framework） | `system` | 小窗资格、前台贴边和防冻结的核心逻辑 |
| 系统界面 | `com.android.systemui` | 小窗菜单和窗口管理入口 |
| 手机管家／安全中心 | `com.miui.securitycenter` | 全局侧边栏及其应用列表 |
| 系统桌面 | `com.miui.home` | 桌面和最近任务中使用的系统小窗接口 |

API 102 将系统框架命名为 `system`。如果管理器显示「系统框架」和「Android 系统」两个项目，选前者。手机管家的 `:ui` 及 `.remote` 进程由包作用域覆盖。

## 怎么验证

- **小窗入口**　打开系统「设置」，在最近任务中尝试小窗，再试之前受限的应用。「设置」在这份固件内置的普通小窗黑名单中。侧边栏应用列表若还在显示旧数据，可退出编辑页再进入，或重新添加该应用。
- **前台贴边**　用一个平时贴边就停止播放的应用，关闭它自己的后台播放功能，保持屏幕点亮，先将普通小窗贴边，再用迷你小窗重复一次。等一两分钟，检查声音和播放进度。单独用系统时钟作判断可能不准，部分计时器会在恢复时补算时间。
- **恢复与退出**　拉回、转全屏或关闭小窗，确认正常操作。同一应用有多个贴边窗口时，最后一个离开贴边状态后才会撤销该 UID 的保护。
- **排查**　在 LSPosed 日志里搜索 `FreePin`。本版系统框架正常注册时应见 `system API 102 hooks=24 skipped=0`，单个客户端进程应见 `hooks=12 skipped=0`。客户端按需启动。

| 日志片段 | 含义 |
| --- | --- |
| `foreground pin selected` | 本次开机后首次选中前台贴边路径 |
| `pin protection entered` | 已登记贴边应用的 UID |
| `skipped freeze for pinned app` | 本次开机后首次拦下针对贴边应用的冻结请求。系统未发起请求时不会出现 |
| `pin protection left` | 对应窗口已解除保护 |
| `skipped (…)` | 有方法、字段或调用在当前系统上不可用。可结合具体名称排查 |

## 范围和限制

- 模块在运行时放宽普通小窗、兼容小窗、从小窗启动 Activity 和前台贴边的名单限制，同时处理禁止调整尺寸的普通应用。保留应用锁和企业管控入口，不修改全局分屏、画中画和开发者选项。
- 贴边保护默认对所有普通应用启用。小米冻结服务按完整 UID 工作，同一 UID 下其他进程也会受益。不同安卓用户的同名应用分开处理。系统共享 UID 不加入防冻结名单。
- 不需要常驻服务、轮询或唤醒锁。应用持续运行可能增加耗电、发热和内存占用。固定方向或专为全屏设计的页面可能出现布局异常。
- 保护针对本版小米 Greeze 及前台贴边策略。应用自身失焦暂停、音频焦点被其他应用占用、锁屏策略、第三方冻结工具和系统低内存杀进程仍可能中断应用。模块没有自动熄屏功能。
- 已完成固件静态核对、主机模拟测试、Android Lint 和 APK 验签。尚未在手机上验证启动、侧边栏、贴边播放或长时间耗电表现。其他 ROM 版本请重新核对方法。

## 停用和恢复

在 LSPosed 中关闭 FreePin 并完整重启，系统会恢复原有判断。模块不改写 ROM、系统设置或云控文件。如果系统仍可用且已开通 ADB，也可以在电脑上卸载并重启。

```powershell
adb uninstall io.github.creepyghast.freepin
adb reboot
```

若系统界面异常且 ADB 不可用，可按所用 Root 框架的安全模式流程暂时停用 LSPosed，然后禁用本模块再启动。使用系统框架模块前建议先确认设备的恢复方式。

## 技术说明

固件元数据为 `Xiaomi/popsicle/popsicle:17/CP2A.260605.016/17OS4.0.261112.160620958.QCPECN.S:user/release-keys`。内置资源 `freeform_black_list` 有 123 项，`abnormal_small_window_blacklist` 有 45 项，`start_from_freeform_black_list_activity` 有 6 项，运行时云控可能更新它们。

1. `WindowPolicy` 处理 `MiuiMultiWindowAdapter`、`MiuiMultiWindowUtils` 和 `MiuiFreeformServiceImpl` 的名单或小窗资格查询。系统的 `addLaunchFreeformActivityOptionIfNeed` 直接读静态列表，因而另在 ATMS 加载设置后清空这个内存列表，并拦截后续补填。普通 Activity 的尺寸判断仅在小窗专用方法中放宽。
2. `MiuiFreeformModePinHandler` 经 `shouldForegroundPin` 调用 `MiuiFreeFormGestureController.needForegroundPin`。模块更改末端判断，让系统自行写入前台标志，恢复动画和清理仍由原系统执行。
3. `PinProtection` 观察 `MiuiFreeFormActivityStack.setStackFreeFormMode` 执行后的状态。ROM 的 `inPinMode()` 覆盖模式 2、3。通过顶部 Activity 的 `getUid()` 识别应用，缺失顶部 Activity 时使用 `Task.effectiveUid`。此 ROM 的小窗栈 `getUid()` 在普通路径返回用户编号，不能直接用作应用 UID。
4. `PinnedApps` 用弱引用分别登记贴边窗口。进入时请求小米服务异步解冻，冻结批次只过滤受保护的 UID，保留其他项的顺序和重复项。单独的 `freezeUid` 路径先执行原服务的权限校验，再沿用 ROM 可见应用的返回值，避免进程未冻结却被写入冻结状态。
5. 通过完整签名匹配，方法不匹配时记录并跳过对应功能。未对第三方 APP 进程、Linux 冻结器或安卓全局进程优先级做统一改写。

## 参考与致谢

- [焕晨 HChenX 的 ForegroundPin](https://github.com/HChenX/ForegroundPin/blob/master/app/src/main/java/com/hchen/foregroundpin/hook/ForegroundPin.java) 提供了 HyperOS 前台贴边判断的线索。原项目同时致谢柚稚的孩纸、yife 和 pedroz。
- [HyperCeiler](https://github.com/ReChronoRain/HyperCeiler) 的 DisableFreeformBlackList 规则提供了小窗名单名称的参考。
- [libxposed API](https://github.com/libxposed/api) 提供现代模块接口。

本模块独立实现，已按目标固件重新核对调用关系。
