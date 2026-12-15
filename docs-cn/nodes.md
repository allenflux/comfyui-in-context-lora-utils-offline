# In-Context LoRA Utils · 节点索引

[返回项目首页](../README.md) · [English](../docs-en/nodes.md)

按 ComfyUI 菜单分组。点击节点名查看接线图、参数和输出。导入 API 工作流时请使用 `class_type` 列中的标识。

接线图用实线表示必填输入和输出，虚线表示可选输入。每组最多画出四个端口，完整顺序见图下方的表格。

<details>
<summary>跳转到菜单分组</summary>

- [ICLoraUtils/AddMaskForICLora](#group-1) (1)
- [InContextUtils/AutoPatch](#group-2) (1)
- [InContextUtils/ConcatContextWindow](#group-3) (1)
- [InContextUtils/CreateContextWindow](#group-4) (1)

</details>

<a name="group-1"></a>

### ICLoraUtils/AddMaskForICLora

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Add Mask For IC Lora](ports-01.md#node-1) | `AddMaskForICLora` | 4 / 3 | `IMAGE` · `MASK` · `INT` |

<a name="group-2"></a>

### InContextUtils/AutoPatch

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Auto Patch](ports-01.md#node-2) | `AutoPatch` | 1 / 1 | `STRING` |

<a name="group-3"></a>

### InContextUtils/ConcatContextWindow

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Concatenate Context Window](ports-01.md#node-3) | `ConcatContextWindow` | 5 / 2 | `IMAGE` · `MASK` · `INT` |

<a name="group-4"></a>

### InContextUtils/CreateContextWindow

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Create Context Window](ports-01.md#node-4) | `CreateContextWindow` | 4 / 2 | `IMAGE` · `MASK` · `STRING` … |
