# Changelog

## 0.1.23 (2026-12-29)

- 扩展兼容范围，新增 Cordis 4.3.1-alpha.1、DSH 0.4.1-alpha.1、Schemastery 3.21.1-alpha.1。
- Add Cordis 4.3.1-alpha.1, DSH 0.4.1-alpha.1, Schemastery 3.21.1-alpha.1 to the supported version ranges.

## 0.1.22 (2026-12-26)

- 兼容目标：DSH 0.4.0-rc.1。保留已有版本范围，验证待完成。
- Compatibility target: DSH 0.4.0-rc.1. Existing version ranges remain; validation is pending.

## 0.1.21 (2026-12-26)

- 安装清单增加对 DSH 0.4.0-alpha.2、Cordis 4.2.2-alpha.4、Schemastery 3.20.2-alpha.4 的支持，原有版本范围保持不变。
- The manifest adds support for DSH 0.4.0-alpha.2, Cordis 4.2.2-alpha.4, Schemastery 3.20.2-alpha.4 and retains the previous version ranges.

## 0.1.20 (2026-12-23)

- 插件安装清单新增 Cordis 4.2.2-alpha.3、Schemastery 3.20.2-alpha.3，保留原版本范围。
- The plugin manifest now accepts Cordis 4.2.2-alpha.3, Schemastery 3.20.2-alpha.3. Previous version ranges remain in the manifest.

## 0.1.19 (2026-12-23)

- 插件安装清单新增 DSH 0.4.0-alpha.1、Cordis 4.2.2-alpha.1、Schemastery 3.20.2-alpha.1、React 19.3.1，保留原版本范围。
- The plugin manifest now accepts DSH 0.4.0-alpha.1, Cordis 4.2.2-alpha.1, Schemastery 3.20.2-alpha.1, React 19.3.1. Previous version ranges remain in the manifest.

## 0.1.16 (2026-10-20)

- Build CSS modules from repository-relative paths and sort their class maps so shipped bundles exclude machine paths and preserve styles across checkout locations.
- CSS 构建使用仓库相对路径并固定类名表顺序，避免产物包含本机路径。


## 0.1.15 (2026-10-19)

- 图片兼容公开 gallery Factory，保留宿主授权读取能力。
- Use the public gallery Factory while preserving Host-authorized image loading.

- 回答卡片兼容 rc.2 的 conversation.user.text Factory，并保留旧宿主投影。
- Render answer cards through the rc.2 user-text Factory while retaining legacy Host projection.

## 0.1.14 (2026-10-13)

- 修正消息渲染优先级；通过公开 Component Factory 与 Rabi 来源卡片共存。
- Correct the ascending renderer priority and share answer cards through a public Component Factory without replacing Rabi source envelopes.

## 0.1.13 (2026-10-10)

- 回答卡片将问题与已回答状态放在同一行，收紧内边距和选项间距，短回答按内容收窄。
- Compact answer receipts combine the question and status in one header, reduce padding and selection spacing, and size short answers to their content.

## 0.1.12 (2026-10-09)

- 回答卡片不再重复声明问题内容插槽，恢复提问面板与消息渲染。
- Keep the question-content slot under its dock owner so answer renderers load without duplicate declarations.

## 0.1.11 (2026-10-09)

- 单选点击即发送；多选与自由文字保留发送操作。发送失败保留回答，阻止重复点击。
- 回答消息显示为卡片，兼容旧版消息，保留时间、复制、普通消息、附件与引用。
- Send single-choice answers on click; retain explicit send for multi-select and free text, preserve failed drafts and prevent duplicate admission.
- Present current and historical answers as cards while retaining copy, timestamps, ordinary messages, attachments and references.

## 0.1.10 (2026-10-07)

- 缩小图标绘制内容约三分之一，增加方框内的留白。
- Reduce icon artwork by one third with a centered, padded viewBox.

## 0.1.9 (2026-10-07)

- 为插件列表提供中英文名称与说明，并发布独立的 SVG 图标。
- Publish English and Chinese plugin display metadata and a dedicated SVG icon.
