---
name: lark-doc-prd-tech-writer
description: 生成、改写和沉淀飞书云文档中的 PRD、技术方案、权限系统设计、流程说明、架构说明、产品需求文档和评审文档。适用于用户要求 Codex 直接写入飞书 Docx/Wiki/我的文档库，使用飞书富文本能力如标题、目录、表格、高亮块、任务清单、分栏、画板、文本绘图 Mermaid flowchart、图表/流程图，或要求把 Markdown/草稿升级为结构化飞书云文档的场景。
---

# 飞书 PRD / 技术文档生成器

## 核心目标

把用户的想法变成可评审、可落地、可继续维护的飞书云文档。默认直接产出到飞书 Docx，而不是只在聊天里给 Markdown 草稿。

优先调用这些已有能力：

- `lark-doc`：创建、读取、局部更新飞书 Docx/Wiki 文档。
- `lark-drive`：需要移动、复制、导入文件或整理云空间位置时使用。
- `lark-whiteboard`：需要编辑已有画板内容或导出画板预览时使用。
- `lark-openapi-explorer`：`lark-doc` XML 无法表达某个飞书原生块时，用原生 Docx OpenAPI 反查和写入。

## 工作流

1. 明确文档类型和落点：PRD、技术方案、接口设计、权限系统、流程说明；默认创建在“我的文档库”，除非用户指定知识库、文件夹或已有文档。
2. 先设计信息架构：标题层级、评审摘要、背景目标、范围边界、流程、数据模型、页面交互、异常规则、验收标准、后续扩展。
3. 使用飞书 XML 创建主体内容。读 `references/document-blueprints.md` 选择 PRD 或技术文档结构；读 `references/lark-blocks.md` 选择富块表达。
4. 对流程、架构、权限模型做视觉化表达：
   - 用户要求“可切换源码/视图”“flowchart 代码”“文本绘图”时，使用飞书文本绘图小组件，不要用画板。
   - 用户要求自由布局、泳道、架构图、视觉说明图时，使用画板；画板要检查节点宽度、连线端点和文字溢出。
   - 简单可读的决策流可用表格或 Mermaid 文本绘图。
5. 写入后做一次验证：fetch 文档概要或用 Docx block list 检查关键块类型，确认不是把“文本绘图”误写成普通代码块或画板。
6. 最后返回文档链接、已使用的飞书特性、任何未能写入的限制或授权缺口。

## 内容质量

文档要像可以直接进入评审会：

- 先给结论和目标，再展开细节。
- 每个流程都写清角色、触发条件、主路径、异常路径、产物。
- 权限、接口、数据类技术文档必须包含边界条件、失败处理、审计/日志、验收标准。
- 不要只堆文字。重要决策用表格，关键流程用文本绘图或画板，风险用高亮块，待确认项用任务清单。
- 避免在文档里解释“如何使用这个文档”或“我使用了什么工具”；只写业务上有价值的内容。

## 飞书特有块策略

按表达意图选块：

- 高亮块：用于背景结论、风险提醒、关键约束。
- 表格：用于角色矩阵、权限矩阵、字段说明、接口参数、验收标准。
- 分栏：用于目标/非目标、业务目标/系统目标、方案对比。
- 任务清单：用于后续扩展、待确认事项、上线检查。
- 画板：用于模型图、架构图、自由布局流程。必须保证文字不溢出，连线不要穿入节点内部。
- 文本绘图：用于 Mermaid flowchart、sequenceDiagram、classDiagram 等需要源码/视图切换的图。

详细写法见 `references/lark-blocks.md`。

## 文本绘图规则

飞书“文本绘图”不是画板。它在 Docx API 中表现为：

- `block_type`: `40`
- 字段：`add_ons`
- 当前已验证的 Mermaid 文本绘图 `component_type_id`: `blk_631fefbbae02400430b8f9f4`
- `record` JSON 字符串通常包含：

```json
{
  "data": "flowchart LR\n...",
  "theme": "default",
  "view": "codeChart"
}
```

如果写入后看起来像画板或普通代码块，必须停止并反查 Docx block list。不要把 `<whiteboard type="mermaid">` 当作文本绘图；它会生成 `block_type=43` 画板。

## 画板规则

生成或重绘画板时优先用 SVG 或 whiteboard-cli 产物，不要让布局由 Mermaid 自动挤压到不可读。

检查项：

- 每个矩形节点宽度足以容纳最长中文文本。
- 连接线从节点边界出发，到节点边界结束，不穿过节点文字。
- 标签与线保持间距，不压到箭头或节点。
- 判断菱形留足左右宽度。
- 画布有足够边距，标题不遮挡内容。

修正已有画板时，先定位 token，再用 `lark-whiteboard +query` 导出预览或 raw/svg，最后 `+update --overwrite` 写回。

## OpenAPI 反查

当飞书 UI 能创建某种块，但 XML/快捷命令无法创建时：

1. 让用户或自己在文档里插入一个最小样例。
2. 用 Docx block list 获取底层结构：

```bash
lark-cli api GET /open-apis/docx/v1/documents/<doc_id>/blocks \
  --as bot \
  --params '{"page_size":500,"document_revision_id":-1}'
```

3. 用 `jq` 查特殊块：

```bash
jq -r '.data.items[] | select(.block_type==40 or .block_type==21 or .block_type==28 or .block_type==43)'
```

4. 记录 `block_type`、字段名、`component_type_id`、`record` schema，再用创建嵌套块接口复刻。

## 授权处理

缺少 user scope 时按 `lark-shared` split-flow 发起最小授权，并等用户回复“已授权”后由 Codex 执行 `auth login --device-code`。缺少 bot scope 时给出开发者后台 `console_url`，不要对 bot 执行用户授权。

常见缺口：

- 文档写入：`docx:document` 或 `docx:document:write_only`
- 画板节点写入：`board:whiteboard:node:create`
- BlockEntity：`block:entity`

## 交付

完成后简短说明：

- 文档链接。
- 写入了哪些主要章节。
- 使用了哪些飞书特性，例如高亮块、表格、画板、文本绘图。
- 是否有授权或 API 限制导致某项降级。
