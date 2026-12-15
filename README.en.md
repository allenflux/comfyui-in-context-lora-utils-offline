# In-Context LoRA Utils

[简体中文](README.md) · English

## About

Arrange reference images and masked edits on a shared canvas for In-Context LoRA. The output includes the coordinates of the edited region.

**Features**

- Set the margin around the mask with `pixel_buffer`
- Add a second image with its own mask
- Read the crop offsets, target dimensions, and full canvas size

<details>
<summary>Supported options for common parameters</summary>

- [Create Context Window](docs-en/ports-01.md#node-4) · `patch_mode`  
  `auto` · `patch_right` · `patch_bottom`

</details>

<a name="catalog"></a>

[Browse all 4 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Build a reference canvas and recover the edit</summary>

1. Prepare the image and mask.
2. Choose a layout direction.
3. Build the canvas and mask.
4. Crop using the saved offsets.

Nodes · [Create Context Window](docs-en/ports-01.md#node-4) · [Concatenate Context Window](docs-en/ports-01.md#node-3)

![Build a reference canvas and recover the edit (Chinese diagram)](docs-cn/art/workflow.svg)

![Create Context Window wiring diagram](docs-cn/art/node-004.svg)

</details>

<details>
<summary>Automatic patch placement</summary>

Only `image2` and `mask2` receive a solid image and a full mask to test automatic patch placement.

Example node · [Auto Patch](docs-en/ports-01.md#node-2)

![Automatic patch placement](docs-cn/art/node-002.svg)

</details>

<details>
<summary>Replace a handbag using a reference photo</summary>

![Replace a handbag using a reference photo](image/v3_object_replacement.png)

</details>

## ComfyUI workflow

[Automatic patch placement · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/048-context-patch-mode.json)

The preview should contain `patch_bottom`.

[Inpaint a region with a context window · JSON](image/context%20window%20inpaint.json)

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-in-context-lora-utils-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Concatenate Context Window`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
