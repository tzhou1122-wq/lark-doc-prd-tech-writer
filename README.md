# lark-doc-prd-tech-writer

用于生成飞书云文档 PRD 和技术方案的 Codex Skill。

这个 Skill 会指导 Codex 将产品想法、业务流程或技术设计整理成结构化飞书 Docx 文档，并尽量使用飞书原生富文本能力，而不是只输出普通 Markdown。

## 能力概览

- 生成 PRD、技术方案、权限系统设计、架构说明、流程说明和评审文档。
- 在具备 `lark-cli` 和飞书权限时，直接写入飞书 Docx / Wiki / 我的文档库。
- 使用飞书原生块能力：标题、高亮块、表格、分栏、任务清单、画板、文本绘图。
- 根据图形意图自动选择合适表达：
  - **画板**：适合自由布局、权限模型、架构图、跨模块关系图。
  - **文本绘图**：适合 Mermaid flowchart、时序图、类图等需要源码/视图切换的图。
- 内置飞书“文本绘图”识别规则，避免把 Mermaid 图误写成普通代码块或画板。
- 提供画板质量检查规则，减少文字溢出、连线穿入节点、标签重叠等问题。

## 安装方式

### 1. 安装飞书 CLI

本 Skill 依赖飞书/Lark CLI：`lark-cli`。团队成员需要先安装并完成本机配置。

推荐安装命令：

```bash
npx skills add larksuite/cli -g -y
```

安装后检查版本：

```bash
lark-cli --version
```

如果第一次使用，需要初始化飞书应用配置：

```bash
lark-cli config init --new
```

初始化完成后，按需要授权飞书文档能力：

```bash
lark-cli auth login --domain docs
```

也可以按最小权限授权，例如只创建新版文档：

```bash
lark-cli auth login --scope "docx:document:create"
```

检查本机配置、登录态和连通性：

```bash
lark-cli doctor
lark-cli whoami
```

### 2. 安装 Skill

将整个目录复制到 Codex 的 skills 目录：

```bash
mkdir -p ~/.codex/skills
cp -R lark-doc-prd-tech-writer ~/.codex/skills/
```

安装后开启新的 Codex 会话，即可被发现和触发。

## 使用方式

可以显式调用：

```text
使用 $lark-doc-prd-tech-writer，设计一份「标准电商售后退款系统」PRD，输出到我的飞书文档库。要求包含业务背景、目标与非目标、角色权限、退款流程、异常场景、页面交互、数据字段、审计日志和验收标准。退款流程用飞书文本绘图生成，权限模型用画板。
```

也可以自然表达需求：

```text
帮我生成一份飞书云文档 PRD，主题是会员等级系统，包含流程图、权限矩阵和验收标准。
```

或者用于技术方案：

```text
使用 $lark-doc-prd-tech-writer，基于下面的接口说明生成一份技术方案文档，要求包含总体架构、接口表、数据模型、异常处理、监控告警和上线验收标准。
```

## 文件说明

```text
SKILL.md
agents/openai.yaml
references/document-blueprints.md
references/lark-blocks.md
```

- `SKILL.md`：Skill 主入口，定义触发场景、总体工作流和核心规则。
- `agents/openai.yaml`：Codex UI 元数据，包括显示名称、简短描述和默认提示词。
- `references/document-blueprints.md`：PRD、技术方案、权限系统专题文档的大纲模板。
- `references/lark-blocks.md`：飞书 Docx 富文本块、画板、文本绘图和 OpenAPI 反查策略。

## 前置条件

这个 Skill 只提供生成文档的方法和规则，实际写入飞书还需要本地环境具备：

- 已安装并配置可用的 `lark-cli`。
- 当前用户已完成 `lark-cli auth login`，或应用机器人具备对应飞书开放平台权限。
- 当前用户或应用机器人拥有目标文档、知识库或目标目录的访问权限。
- 文档创建/写入权限，例如 `docx:document:create`、`docx:document` 或 `docx:document:write_only`。
- 如需创建或编辑画板，可能需要 `board:whiteboard:node:create`。
- 如需写入某些飞书原生小组件块，可能需要通过 OpenAPI 反查结构并补充对应权限。

## 画板说明

飞书画板适合承载自由布局的视觉表达，尤其适合产品和技术文档中的关系图、模型图和架构图。

适合使用画板的内容：

- 权限模型、角色关系、数据范围模型。
- 系统架构、模块依赖、上下游调用关系。
- 跨页面或跨角色的业务流程。
- 多对象关系、分层结构、泳道图、里程碑图。
- 需要精确控制节点位置、连线、颜色和空间布局的图。

不建议使用画板的内容：

- 只需要展示 Mermaid 源码并可切换源码/视图的流程图，这类应使用“文本绘图”。
- 简单字段说明、接口参数、验收标准，这类优先用表格。
- 普通段落、短列表或轻量提示信息。

画板生成质量要求：

- 节点宽度要能容纳最长中文文本，避免文字溢出。
- 连线应从节点边界连接到节点边界，不要穿入节点内部。
- 连线标签要与线条和节点保持间距，避免压住箭头或文字。
- 判断菱形、流程节点、分组框要留足上下左右边距。
- 画布整体要留白充足，标题、工具栏区域和主体图形不要互相遮挡。

实现建议：

- 新建简单画板时，可通过飞书 Docx XML 插入 `<whiteboard type="svg">...</whiteboard>`。
- 需要可编辑节点或更新已有画板时，使用 `lark-whiteboard` 查询和更新画板内容。
- 对布局要求较高的图，优先用 SVG 或 whiteboard-cli 生成，减少 Mermaid 自动布局导致的文字压线、连线穿块等问题。
- 更新已有画板前，先定位画板 token，再导出预览或 raw/svg 结构，确认要修改的对象。

## 文本绘图说明

飞书“文本绘图”不是画板。

当前已验证的飞书文本绘图结构：

```text
block_type = 40
component_type_id = blk_631fefbbae02400430b8f9f4
```

其 `record` 中保存 Mermaid 源码、主题和视图状态，例如：

```json
{
  "data": "flowchart LR\n    A[开始] --> B[结束]",
  "theme": "default",
  "view": "codeChart"
}
```

注意：`<whiteboard type="mermaid">` 会生成画板，不是飞书文本绘图。

## 适合场景

- 产品经理希望快速生成可评审的 PRD。
- 技术负责人希望把方案草稿整理为正式技术设计文档。
- 团队需要统一飞书文档结构、表达风格和图形生成方式。
- 需要频繁生成权限系统、流程系统、后台管理系统、数据平台等复杂业务文档。

## 不适合场景

- 只需要普通 Markdown 草稿，不需要写入飞书。
- 不希望 Codex 调用飞书或 OpenAPI。
- 需要完全自定义飞书 UI 组件，但没有可反查的样例块或组件 schema。
