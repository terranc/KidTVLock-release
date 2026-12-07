# Changelog

## [0.1.19] - 2026-12-07

### Changed
- 第 4 步改为通过通用特征识别厂商/系统自带桌面（非 `-3` 系统包、`SYSTEM`/`UPDATED_SYSTEM_APP` 标志、与 `android` 同平台签名或正优先级），移除 `com.jamdeo.tv.vod` 硬编码，前后端同步过滤伪装在用户包列表中的厂商 HOME。
- 除 Sony、Samsung 仅设置默认桌面（不主动禁用原生桌面）外，其它品牌在设为默认桌面后自动禁用厂商主桌面及安全的附属桌面（自动跳过 `android.uid.system`、已启用无障碍服务所在包及受保护系统组件），防止重启电视后回弹回自带桌面。

### Fixed
- 解耦“禁止选作真实桌面”与“禁止禁用”的保护列表，使海信同平台签名负一屏组件（如 `com.hisense.widget.pro`）可随主桌面一并自动禁用并写入恢复记录，且支持“恢复原桌面”一键还原。
- 主动禁用遇到 ROM 拒绝或静默忽略时自动清理未生效条目并记录警告，不阻断已生效的默认桌面；若禁用触发系统回退则立即重启用或完整回滚至原默认桌面。
- 修复系统 OTA 重新启用已记录厂商桌面后，再次执行第 4 步被历史恢复记录跳过的问题。

## [0.1.18] - 2026-09-21

### Fixed
- 第 4 步支持多个厂商桌面接续占用 HOME 的情况：每次设置失败后重新识别实际默认桌面，逐个处理可安全禁用的厂商桌面，验证成功即停止。
- 禁用前将多包恢复记录写入电视并回读确认；失败时尝试恢复本轮全部桌面，恢复未完成时保留记录，重启安装助手后仍可通过“恢复原桌面”继续恢复。
- 遇到初始化组件、系统设置、兜底桌面、用户选定的真实桌面或其它第三方应用时停止禁用；保留电视原有的禁用包状态。
- 默认桌面设置严格校验实际 HOME component，查询失败或无法识别时不再误报成功；设置与恢复命令统一使用用户 0。

## [0.1.17] - 2026-08-16

### Fixed
- 第 4 步在电视上还装着旧版童视锁时不再直接判失败：应用刚拉起时桌面入口可能尚未就绪，现在会短暂等待并重试确认。
- 第 4 步失败提示改为优先建议升级童视锁，不再误导用户先去电视上设置密码。

## [0.1.16] - 2026-08-15

### Fixed
- 第 4 步过滤海信 Widget（`com.hisense.widget*`）：不出现在解锁后桌面选项里，也不会被当成要禁用的系统桌面。

## [0.1.15] - 2026-08-14

### Fixed
- 第 4 步写入真实桌面广播仍失败时不再整步中止，继续把童视锁设为默认桌面。
- 禁用系统桌面时优先禁当前默认 HOME；海信 VIDAA 的 `com.jamdeo.tv.vod` 即使出现在第三方包列表里，也不再当成解锁后桌面，并按 HOME 优先级兜底选中。
- Shift 选择本地 APK 安装时允许版本降级（`adb install -r -d`）。电视上已是更新版本时，不再只报 `INSTALL_FAILED_VERSION_DOWNGRADE`。

## [0.1.14] - 2026-08-14

### Added
- 高级诊断栏增加 ADB 终端：连接电视后可直接执行一次性 ADB 命令，自动打到当前设备，不必再输入 `adb connect`。
- 命令失败（被拒绝、超时、非 0 退出）会写入诊断日志，方便复制给客服。

### Changed
- 空 `shell`、不带 `-d` 的 `logcat`、`shell top` 等会挂起的命令会被拒绝；单条命令超时 30 秒。

## [0.1.13] - 2026-08-14

### Fixed
- 保存真实桌面、保存/读取原桌面恢复信息时，ADB 广播补上 `-f 0x20`，让刚安装或刚被 force-stop 的童视锁也能收到命令。海信等 ROM 此前会回 `result=0`，第 4 步无法把推荐桌面记为解锁后入口。
- 上述广播第一次返回 `result=0` 时自动再发一次。

## [0.1.12] - 2026-08-13

### Changed
- 安装童视锁后不再设置缺省初始密码：应用首次运行直接进入二维码界面，未设置口令时开机/亮屏/桌面拉起直接进入真实桌面。安装流程不再发送初始密码广播，Step 2 只安装 APK 并校验包存在。

## [0.1.11] - 2026-08-07

### Changed
- 版本维护发布：同步安装助手版本号与打包元数据（无功能变更）。

## [0.1.10] - 2026-07-26

### Fixed
- 执行日志、默认桌面诊断和后端错误文本统一使用英文，不再跟随界面语言切换。
- 设备所有者设置失败时保持设备所有者模式的失败语义，不再错误降级为可被普通卸载的活跃管理员。

## [0.1.9] - 2026-07-25

### Fixed
- 防卸载（设备所有者）设置失败时不再降级为 `dpm set-active-admin`。活跃管理员仍可被普通卸载，假报"防卸载已开启"会误导用户、毫无意义。
- `set-device-owner` 失败时 UI 仅提示"当前电视系统受限，防卸载设置失败。设备不支持设备所有者…"；原始 ADB 异常堆栈只记录到日志面板，不再暴露给用户。
- 修正 `dumpsys device_policy` 的状态识别语义：仅当出现真正的 `Device Owner` 段才视为防卸载已开启，避免把仅活跃管理员误判为已启用防卸载。

## [0.1.8] - 2026-07-25

### Fixed
- Detect KidTVLock device-admin/owner status via `dumpsys device_policy` instead of `dpm list-owners`, which some customized ROMs (e.g. Hisense VIDAA) do not implement.
- Fall back to `dpm set-active-admin` when `set-device-owner` fails on customized ROMs, so the防卸载 button no longer aborts with a raw stack trace.
- Keep the original ADB error stack in the log panel only; surface a concise "当前电视系统受限，防卸载设置失败" message in the UI.

## [0.1.7] - 2026-07-25

### Fixed
- Pin all device-specific ADB commands to the TV selected during connection, preventing offline emulators or other transports from causing `more than one device/emulator` errors.
- Retry the initial password broadcast once when a TV ROM returns `result=0`, while preserving the raw results if the retry is not confirmed.

## [0.1.6] - 2026-07-02

### Added
- Enable a KidTVLock accessibility HOME fallback when a TV ROM keeps another default HOME such as `FallbackHome` despite accepting the default-home command.

### Fixed
- Verify expected release assets before dispatching release-site synchronization.

## [0.1.5] - 2026-07-02

### Fixed
- Package the Windows ADB runtime DLLs with the installer so bundled `adb.exe` starts without requiring users to copy `AdbWinApi.dll` manually.
- Fail Windows builds early when required ADB runtime DLLs are missing.

## [0.1.4] - 2026-07-01

### Fixed
- Include stopped packages when sending the initial password broadcast so freshly installed KidTVLock builds can receive the setup command on stricter TV ROMs such as fengOS.

## [0.1.3] - 2026-06-26

### Added
- Hold Shift and click the install button to choose a local APK file and install it directly to the TV, bypassing the remote download. Useful for installing debug builds or older versions.
- Add `tauri-plugin-dialog` for native file picker support.

### Changed
- Improve default home diagnostics: log HOME list and disabled packages before and after setup, and provide more specific failure messages when the TV ROM rejects the default home change despite KidTVLock being a candidate.
- Show diagnostic log details (HOME list, disabled packages) in production builds for better support.

### Fixed
- Shift+click local APK install no longer triggers an unnecessary remote version check before opening the file dialog.

## [0.1.2] - 2026-06-21

### Changed
- Reduce installer window size from 1440x980 to 1280x820 for better small screen compatibility.
- Optimize UI layout spacing and padding to fit the smaller window.
- Update app icons with refined visual appearance.

### Fixed
- Add Windows arm64 installer build support.
- Publish tools packages to release repository during sync.
- Sync supported installer assets correctly.

## [0.1.1] - 2026-06-20

### Changed
- Publish the desktop installer release flow for both `terranc/KidTVLock-Tools` and the shared `terranc/KidTVLock` release repository.
- Refresh release sync skill copies and manifests across supported agent surfaces.

### Fixed
- Keep release-note fallback generation from failing when the latest tag is not yet resolvable during sync.
