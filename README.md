# Shortcut settings QA

Implementation: `43f80e2` on `feat/shortcut-rename-editable-settings`.

Tested on macOS arm64 with Chromium using the repository's existing desktop renderer bridge fixture and a real isolated Paseo daemon. This is renderer coverage, not a packaged Electron smoke test. Native Windows/Linux, iOS and Android were not run. The Shortcuts settings page is desktop-only; mobile visibility is unchanged.

- [Verification output](checks.md)
- [Preference persistence recording](preferences.webm): default off, enable, reload, still enabled, disable, reload, still disabled.
- [Workspace rename recording](rename-workspace.webm): bind keys in Settings, rename current workspace, reload, invoke again.
- [Current tab rename recording](rename-tab.webm): bind keys in Settings, rename focused terminal tab.
- [Pane focus recording](pane-focus.webm): composer retains focus with toggle off; after enabling, Cmd+Shift+Right focuses the right launcher and Cmd+Shift+Left returns to composer.

The bridge fixture does not implement daemon lifecycle status, so recordings may include its existing transient status toast. The daemon used for workspace and terminal operations is real and isolated.

![Workspace rename setting](shortcut-settings.png)
![Current tab rename and pane focus toggle](tab-shortcut-settings.png)

## Ctrl+number tab navigation

[Recording](tab-number-shortcut.webm): rebind Jump to tab by pressing Ctrl+1; UI shows Ctrl+1–9; Ctrl+1 and Ctrl+2 select distinct tabs before and after reload. The renderer fixture uses macOS shortcuts.

![Tab number shortcut](tab-number-shortcut.png)
