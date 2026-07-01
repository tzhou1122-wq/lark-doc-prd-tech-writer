# 飞书块与写入策略

## Docx XML 常用表达

创建或局部更新文档主体时优先用 `lark-cli docs +create/+update` 的 XML。

常用标签：

```xml
<title>标题</title>
<h1>一级标题</h1>
<h2>二级标题</h2>
<p>正文 <b>加粗</b></p>
<ul><li>要点</li></ul>
<ol><li>步骤</li></ol>
<callout emoji="📌" background-color="rgb(240,244,255)" border-color="rgb(130,167,252)" text-color="rgb(36,91,219)">
  <p><b>文档目标：</b>一句话总结。</p>
</callout>
<checkbox checked="false">待确认事项</checkbox>
<table>
  <thead><tr><th>字段</th><th>说明</th></tr></thead>
  <tbody><tr><td>role_id</td><td>角色 ID</td></tr></tbody>
</table>
```

## 画板

适合自由布局图。创建时可以用：

```xml
<whiteboard type="svg">
  <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 600">...</svg>
</whiteboard>
```

注意：

- `<whiteboard type="mermaid">` 会生成画板，不是文本绘图。
- 图形类文档尽量用 SVG 控制节点尺寸和连线坐标。
- 如果用户指出“文字超出”“连线进入区块”，优先重绘 SVG：加宽节点、扩大画布、让路径停在节点边界。

## 文本绘图

飞书“文本绘图”可切换源码/视图，适合 Mermaid。

已验证结构：

```json
{
  "block_type": 40,
  "add_ons": {
    "component_type_id": "blk_631fefbbae02400430b8f9f4",
    "record": "{\"data\":\"flowchart LR\\n    A[开始] --> B[结束]\",\"theme\":\"default\",\"view\":\"codeChart\"}"
  }
}
```

用 Docx 创建嵌套块接口插入：

```bash
lark-cli api POST /open-apis/docx/v1/documents/<doc_id>/blocks/<parent_block_id>/descendant \
  --as bot \
  --params '{"document_revision_id":-1}' \
  --data @create_text_drawing.json
```

`create_text_drawing.json` 示例：

```json
{
  "children_id": ["flow1"],
  "index": -1,
  "descendants": [
    {
      "block_id": "flow1",
      "block_type": 40,
      "add_ons": {
        "component_type_id": "blk_631fefbbae02400430b8f9f4",
        "record": "{\"data\":\"flowchart LR\\n    A[开始] --> B[结束]\",\"theme\":\"default\",\"view\":\"codeChart\"}"
      }
    }
  ]
}
```

如果插入失败：

- 确认父块可创建子块；根节点可用 document_id 作为 parent block id。
- 确认当前身份有文档编辑权限。
- 如果飞书变更了文本绘图组件，手动插入一个样例后用 block list 反查新的 `component_type_id` 和 `record`。

## 原生流程图/UML 块

Docx 查询模型中存在 `block_type=21`，但创建接口可能返回 `1770029 block not support to create`。遇到这种情况不要继续猜参数；改用文本绘图或让用户手动插入样例后反查。

## 验证命令

检查文档里是否有文本绘图：

```bash
lark-cli api GET /open-apis/docx/v1/documents/<doc_id>/blocks \
  --as bot \
  --params '{"page_size":500,"document_revision_id":-1}' \
| jq -r '.data.items[] | select(.block_type==40) | [.block_id,.add_ons.component_type_id,.add_ons.record] | @tsv'
```

检查画板：

```bash
lark-cli api GET /open-apis/docx/v1/documents/<doc_id>/blocks \
  --as bot \
  --params '{"page_size":500,"document_revision_id":-1}' \
| jq -r '.data.items[] | select(.block_type==43) | [.block_id,.board.token] | @tsv'
```
