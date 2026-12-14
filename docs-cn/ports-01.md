# Comfyui-In-Context-Lora-Utils · 接线图册

[返回节点索引](../README.md#catalog)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Add Mask For IC Lora](#node-1) | `AddMaskForICLora` | 4 / 3 | `IMAGE` · `MASK` · `INT` |
| [Auto Patch](#node-2) | `AutoPatch` | 1 / 1 | `STRING` |
| [Concatenate Context Window](#node-3) | `ConcatContextWindow` | 5 / 2 | `IMAGE` · `MASK` · `INT` |
| [Create Context Window](#node-4) | `CreateContextWindow` | 4 / 2 | `IMAGE` · `MASK` · `STRING` … |

<a name="node-1"></a>

### Add Mask For IC Lora

工作流标识 `AddMaskForICLora`　·　菜单 `ICLoraUtils/AddMaskForICLora`

```mermaid
flowchart LR
    N["Add Mask For IC Lora"]
    A["first_image · IMAGE<br/>output_length · INT<br/>patch_color · COMBO<br/>patch_mode · COMBO"] -->|必填| N
    B["first_mask · MASK<br/>second_image · IMAGE<br/>second_mask · MASK"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>MASK<br/>x_offset · INT<br/>y_offset · INT<br/>另有 4 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `first_image` | `IMAGE` | 图像批次 |
| 必填 | `output_length` | `INT` | 整数 |
| 必填 | `patch_color` | `COMBO` | 下拉选项 |
| 必填 | `patch_mode` | `COMBO` | 下拉选项 |
| 可选 | `first_mask` | `MASK` | 遮罩 |
| 可选 | `second_image` | `IMAGE` | 图像批次 |
| 可选 | `second_mask` | `MASK` | 遮罩 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |
| 输出 3 | `x_offset` | `INT` | 整数 |
| 输出 4 | `y_offset` | `INT` | 整数 |
| 输出 5 | `target_width` | `INT` | 整数 |
| 输出 6 | `target_height` | `INT` | 整数 |
| 输出 7 | `total_width` | `INT` | 整数 |
| 输出 8 | `total_height` | `INT` | 整数 |

可作为工作流执行终点。

<a name="node-2"></a>

### Auto Patch

工作流标识 `AutoPatch`　·　菜单 `InContextUtils/AutoPatch`

```mermaid
flowchart LR
    N["Auto Patch"]
    A["image2 · IMAGE"] -->|必填| N
    B["mask2 · MASK"] -->|可选| N
    N -->|输出| Z["patch_mode · STRING<br/>patch_type · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image2` | `IMAGE` | 图像批次 |
| 可选 | `mask2` | `MASK` | 遮罩 |
| 输出 1 | `patch_mode` | `STRING` | 文本 |
| 输出 2 | `patch_type` | `STRING` | 文本 |

<a name="node-3"></a>

### Concatenate Context Window

工作流标识 `ConcatContextWindow`　·　菜单 `InContextUtils/ConcatContextWindow`

```mermaid
flowchart LR
    N["Concatenate Context Window"]
    A["first_image · IMAGE<br/>output_length · INT<br/>patch_color · COMBO<br/>patch_mode · COMBO<br/>另有 1 项"] -->|必填| N
    B["second_image · IMAGE<br/>second_mask · MASK"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>MASK<br/>target_width · INT<br/>target_height · INT<br/>另有 4 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `first_image` | `IMAGE` | 图像批次 |
| 必填 | `output_length` | `INT` | 整数 |
| 必填 | `patch_color` | `COMBO` | 下拉选项 |
| 必填 | `patch_mode` | `COMBO` | 下拉选项 |
| 必填 | `patch_type` | `COMBO` | 下拉选项 |
| 可选 | `second_image` | `IMAGE` | 图像批次 |
| 可选 | `second_mask` | `MASK` | 遮罩 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |
| 输出 3 | `target_width` | `INT` | 整数 |
| 输出 4 | `target_height` | `INT` | 整数 |
| 输出 5 | `x_offset` | `INT` | 整数 |
| 输出 6 | `y_offset` | `INT` | 整数 |
| 输出 7 | `total_width` | `INT` | 整数 |
| 输出 8 | `total_height` | `INT` | 整数 |

<a name="node-4"></a>

### Create Context Window

工作流标识 `CreateContextWindow`　·　菜单 `InContextUtils/CreateContextWindow`

```mermaid
flowchart LR
    N["Create Context Window"]
    A["input_image · IMAGE<br/>input_mask · MASK<br/>patch_mode · COMBO<br/>patch_type · COMBO"] -->|必填| N
    B["output_length · INT<br/>pixel_buffer · INT"] -->|可选| N
    N -->|输出| Z["prepared_image · IMAGE<br/>prepared_mask · MASK<br/>patch_mode · STRING<br/>x_offset_of_ori · INT<br/>另有 4 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `input_image` | `IMAGE` | 图像批次 |
| 必填 | `input_mask` | `MASK` | 遮罩 |
| 必填 | `patch_mode` | `COMBO` | 下拉选项 |
| 必填 | `patch_type` | `COMBO` | 下拉选项 |
| 可选 | `output_length` | `INT` | 整数 |
| 可选 | `pixel_buffer` | `INT` | 整数 |
| 输出 1 | `prepared_image` | `IMAGE` | 图像批次 |
| 输出 2 | `prepared_mask` | `MASK` | 遮罩 |
| 输出 3 | `patch_mode` | `STRING` | 文本 |
| 输出 4 | `x_offset_of_ori` | `INT` | 整数 |
| 输出 5 | `y_offset_of_ori` | `INT` | 整数 |
| 输出 6 | `scale` | `FLOAT` | 浮点数 |
| 输出 7 | `crop_area` | `IMAGE` | 图像批次 |
| 输出 8 | `crop_mask` | `MASK` | 遮罩 |

[返回节点索引](../README.md#catalog)
