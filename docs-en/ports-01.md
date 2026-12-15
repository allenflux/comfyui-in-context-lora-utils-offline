# In-Context LoRA Utils · Node reference

[Node index](nodes.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Add Mask For IC Lora](#node-1) | `AddMaskForICLora` | 4 / 3 | `IMAGE` · `MASK` · `INT` |
| [Auto Patch](#node-2) | `AutoPatch` | 1 / 1 | `STRING` |
| [Concatenate Context Window](#node-3) | `ConcatContextWindow` | 5 / 2 | `IMAGE` · `MASK` · `INT` |
| [Create Context Window](#node-4) | `CreateContextWindow` | 4 / 2 | `IMAGE` · `MASK` · `STRING` … |

<a name="node-1"></a>

### Add Mask For IC Lora

Workflow ID `AddMaskForICLora` · Menu `ICLoraUtils/AddMaskForICLora`

![Add Mask For IC Lora · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `first_image` | `IMAGE` | Image batch |
| Required | `output_length` | `INT` | Integer |
| Required | `patch_color` | `COMBO` | Dropdown |
| Required | `patch_mode` | `COMBO` | Dropdown |
| Optional | `first_mask` | `MASK` | Mask |
| Optional | `second_image` | `IMAGE` | Image batch |
| Optional | `second_mask` | `MASK` | Mask |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |
| Output 3 | `x_offset` | `INT` | Integer |
| Output 4 | `y_offset` | `INT` | Integer |
| Output 5 | `target_width` | `INT` | Integer |
| Output 6 | `target_height` | `INT` | Integer |
| Output 7 | `total_width` | `INT` | Integer |
| Output 8 | `total_height` | `INT` | Integer |

This node can serve as a workflow output.

<a name="node-2"></a>

### Auto Patch

Workflow ID `AutoPatch` · Menu `InContextUtils/AutoPatch`

![Auto Patch · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image2` | `IMAGE` | Image batch |
| Optional | `mask2` | `MASK` | Mask |
| Output 1 | `patch_mode` | `STRING` | Text |
| Output 2 | `patch_type` | `STRING` | Text |

<a name="node-3"></a>

### Concatenate Context Window

Workflow ID `ConcatContextWindow` · Menu `InContextUtils/ConcatContextWindow`

![Concatenate Context Window · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `first_image` | `IMAGE` | Image batch |
| Required | `output_length` | `INT` | Integer |
| Required | `patch_color` | `COMBO` | Dropdown |
| Required | `patch_mode` | `COMBO` | Dropdown |
| Required | `patch_type` | `COMBO` | Dropdown |
| Optional | `second_image` | `IMAGE` | Image batch |
| Optional | `second_mask` | `MASK` | Mask |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |
| Output 3 | `target_width` | `INT` | Integer |
| Output 4 | `target_height` | `INT` | Integer |
| Output 5 | `x_offset` | `INT` | Integer |
| Output 6 | `y_offset` | `INT` | Integer |
| Output 7 | `total_width` | `INT` | Integer |
| Output 8 | `total_height` | `INT` | Integer |

<a name="node-4"></a>

### Create Context Window

Workflow ID `CreateContextWindow` · Menu `InContextUtils/CreateContextWindow`

![Create Context Window · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `input_image` | `IMAGE` | Image batch |
| Required | `input_mask` | `MASK` | Mask |
| Required | `patch_mode` | `COMBO` | Dropdown |
| Required | `patch_type` | `COMBO` | Dropdown |
| Optional | `output_length` | `INT` | Integer |
| Optional | `pixel_buffer` | `INT` | Integer |
| Output 1 | `prepared_image` | `IMAGE` | Image batch |
| Output 2 | `prepared_mask` | `MASK` | Mask |
| Output 3 | `patch_mode` | `STRING` | Text |
| Output 4 | `x_offset_of_ori` | `INT` | Integer |
| Output 5 | `y_offset_of_ori` | `INT` | Integer |
| Output 6 | `scale` | `FLOAT` | Float |
| Output 7 | `crop_area` | `IMAGE` | Image batch |
| Output 8 | `crop_mask` | `MASK` | Mask |

[Node index](nodes.md)
