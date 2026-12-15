# In-Context LoRA Utils · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<details>
<summary>Jump to a menu</summary>

- [ICLoraUtils/AddMaskForICLora](#group-1) (1)
- [InContextUtils/AutoPatch](#group-2) (1)
- [InContextUtils/ConcatContextWindow](#group-3) (1)
- [InContextUtils/CreateContextWindow](#group-4) (1)

</details>

<a name="group-1"></a>

### ICLoraUtils/AddMaskForICLora

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Add Mask For IC Lora](ports-01.md#node-1) | `AddMaskForICLora` | 4 / 3 | `IMAGE` · `MASK` · `INT` |

<a name="group-2"></a>

### InContextUtils/AutoPatch

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Auto Patch](ports-01.md#node-2) | `AutoPatch` | 1 / 1 | `STRING` |

<a name="group-3"></a>

### InContextUtils/ConcatContextWindow

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Concatenate Context Window](ports-01.md#node-3) | `ConcatContextWindow` | 5 / 2 | `IMAGE` · `MASK` · `INT` |

<a name="group-4"></a>

### InContextUtils/CreateContextWindow

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Create Context Window](ports-01.md#node-4) | `CreateContextWindow` | 4 / 2 | `IMAGE` · `MASK` · `STRING` … |
