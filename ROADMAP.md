# ROADMAP

## 当前状态

插件已适配 DeepSeek Harness `0.4.1-alpha.1`，当前源码版本为 `0.2.0`。安装声明使用 `engines.dsh`，Client 依赖通过 `dsh.client.inject` 固定；设置行选中态已增强可见性。

## 最近完成

- 2026-12-31 17:09：增强设置行按钮的选中态、悬停态和键盘焦点样式，并为减少动态效果的用户关闭过渡动画。
- 2026-12-31 16:39：更新 DSH 兼容声明、Client 注入图、输入法与保留组合键处理，以及 `app.asar` 契约自检。

## 最近验证

- 2026-12-31 17:09：`node --check index.js && node --check client.js && node test.mjs` 通过，逻辑单测 32/32。
- 2026-12-31 16:39：`node --check index.js && node --check client.js && node test.mjs` 通过，逻辑单测 32/32。
- 2026-12-31 16:39：`DSH_ASAR=/Applications/DeepSeek Harness.app/Contents/Resources/app.asar node tools/asar.mjs check` 通过，8/8 契约通过。

## 待确认

- 重新安装到目标 profile 后，需要在真实输入框中人工确认设置行与 `Enter` / `Ctrl+Enter` 行为一致；本轮未修改 DSH profile，也未替用户执行安装。
