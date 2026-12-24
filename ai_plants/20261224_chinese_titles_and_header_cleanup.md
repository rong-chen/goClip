# 标题中文化与顶栏精简

## 修改内容
- 在 `app/frontend/src/components/HeaderBar.vue` 中将标题替换为中文“剪贴板”，并移除下方的加密标识文案。
- 在 `app/frontend/src/App.vue` 中移除顶部标题栏中的“GoClip - 本地加密剪贴板”文字。
- 在 `app/frontend/index.html`、`app/frontend/src/views/SettingsView.vue`、`app/main.go`、`app/system/tray_darwin.m` 与 `app/system/tray_windows.go` 中将窗口标题、托盘提示及菜单标题统一替换为中文。
