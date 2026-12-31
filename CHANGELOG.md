# CHANGELOG

## 0.2.1 -- 2026-12-31

提升设置页中 Enter / Shift+Enter / Ctrl+Enter 选中动作的视觉辨识度。

- 选中项增加品牌色边框、阴影和半粗文字。
- 未选中项降低对比度，悬停和键盘焦点状态更清晰。
- 遵循 `prefers-reduced-motion`，减少动态效果。

## 0.2.0 -- 2026-12-31

适配 DeepSeek Harness `0.4.1-alpha.1`。

- 使用 `engines.dsh` 与新版 `dsh.client.inject` 声明，修正旧兼容范围导致的安装拒绝。
- 对齐新版输入编辑器：放行 `AltGraph`、`Ctrl/Cmd+Shift+Enter` 与 `Ctrl+Meta+Enter`，并识别输入框组合状态。
- 更新当前 `app.asar` 契约自检与 `@deepseek-ai/schemastery` 版本。

## 0.1.0 -- 2026-10-04

首个公开版本。

- 输入框的 `Enter` / `Shift+Enter` / `Ctrl(Cmd)+Enter` 各自可选「发送消息」或「换行」。
- 设置 → 通用 增加一行「输入快捷键」，中英双语。
- 偏好写入 profile 的 Cordis 补丁层（`ctx.configForms` + 宿主 `volatile` Config），按设备与平台独立保存。
- 默认值与引擎原生键位表逐字一致：未改动偏好时不拦截任何按键。
- 实现边界：只改写原事件的修饰键，不重放合成事件、不阻断传播、不接管引擎语义、不提供宿主 HTTP 路由。
- 单测覆盖手势识别与改写决策（27 项）；`tools/asar.mjs check` 可在 DSH 升级后核对所依赖的引擎契约。
