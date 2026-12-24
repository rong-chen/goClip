# 修复快捷键触发崩溃与返回按钮样式调整

## 修改内容
- 在 `app/system/hotkey_darwin.go` 中将 `goHotkeyTriggered` 回调改为异步协程执行，避免在 macOS 主线程同步调用窗口运行时方法导致崩溃。
- 在 `app/system/hotkey_darwin.m` 中补充 `GetEventParameter` 返回状态判断。
- 在 `app/system/tray_darwin.m` 中为 `isMacWindowFrontAndActive` 增加主线程安全调度，确保在非主线程查询窗口状态时切回主线程执行。
- 在 `app/frontend/src/views/SettingsView.vue` 和 `app/frontend/src/views/CronTasksView.vue` 中移除返回按钮右侧的文字，调整为与顶栏一致的纯图标按钮样式。
