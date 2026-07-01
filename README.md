# lark-doc-prd-tech-writer

Codex skill for generating Feishu/Lark cloud PRDs and technical design documents.

This skill helps Codex turn product or engineering ideas into structured Feishu Docx documents with rich native blocks: headings, callouts, tables, columns, checklists, whiteboards, and Mermaid-based text drawings.

## What It Does

- Creates PRDs, technical proposals, permission-system designs, architecture notes, and review documents.
- Writes directly to Feishu Docx/Wiki documents when `lark-cli` access is available.
- Uses Feishu-native rich blocks instead of plain Markdown where possible.
- Chooses between whiteboards and text drawings based on the diagram intent.
- Preserves the important distinction between:
  - **Whiteboard**: free-layout visual diagrams.
  - **Text drawing**: Mermaid diagrams that can switch between source and rendered view in Feishu.

## Install

Copy this folder into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R lark-doc-prd-tech-writer ~/.codex/skills/
```

Start a new Codex session after installation so the skill can be discovered.

## Usage

Invoke it explicitly:

```text
Use $lark-doc-prd-tech-writer to generate a Feishu PRD for a standard ecommerce refund system and write it to my document library.
```

Chinese prompt example:

```text
使用 $lark-doc-prd-tech-writer，设计一份「标准电商售后退款系统」PRD，输出到我的飞书文档库。要求包含业务背景、目标与非目标、角色权限、退款流程、异常场景、页面交互、数据字段、审计日志和验收标准。退款流程用飞书文本绘图生成，权限模型用画板。
```

It can also be triggered naturally by asking Codex to create a Feishu PRD or technical document.

## Included Files

```text
SKILL.md
agents/openai.yaml
references/document-blueprints.md
references/lark-blocks.md
```

- `SKILL.md`: Main skill instructions and workflow.
- `agents/openai.yaml`: UI metadata for Codex skill discovery.
- `references/document-blueprints.md`: PRD, technical design, and permission-system document structures.
- `references/lark-blocks.md`: Feishu Docx block strategies, including whiteboard and text-drawing details.

## Feishu Requirements

This skill depends on existing Feishu/Lark tooling and permissions:

- `lark-cli` must be configured locally.
- User or bot identity must have access to the target document location.
- Document writing requires Docx scopes such as `docx:document` or `docx:document:write_only`.
- Whiteboard editing may require `board:whiteboard:node:create`.
- Some native block operations may require OpenAPI exploration and additional scopes.

## Notes

- The verified Feishu text-drawing component currently uses `block_type=40` and `component_type_id=blk_631fefbbae02400430b8f9f4`.
- `<whiteboard type="mermaid">` creates a whiteboard, not Feishu text drawing.
- For diagram quality, generated whiteboards should be checked for text overflow, line overlap, and connector endpoints.
