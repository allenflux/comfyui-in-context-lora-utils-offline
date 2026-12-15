# In-Context LoRA Utils

简体中文 · [English](README.en.md)

## 简介

将参考图、待编辑图和遮罩排进同一张画布，供 In-Context LoRA 使用。

**主要功能**

- 用 `pixel_buffer` 指定遮罩周围保留的像素范围
- 可选第二张图及其独立遮罩
- 同时返回目标区域的偏移量、宽高和完整画布尺寸

<details>
<summary>常用参数的可选值</summary>

- [Create Context Window](docs-cn/ports-01.md#node-4) · `patch_mode`  
  `auto` · `patch_right` · `patch_bottom`

</details>

<a name="catalog"></a>

[查看全部 4 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>拼接参考图并取回编辑区域</summary>

把参考图和待编辑区域拼到同一张画布上，生成对应的遮罩。保留画布偏移量和目标宽高，生成后就能准确裁出需要的部分。

相关节点　[Create Context Window](docs-cn/ports-01.md#node-4) · [Concatenate Context Window](docs-cn/ports-01.md#node-3)

![拼接参考图并取回编辑区域](docs-cn/art/workflow.svg)

![Create Context Window 接线图](docs-cn/art/node-004.svg)

</details>

<details>
<summary>自动选择拼接模式</summary>

仅为 `image2` 和 `mask2` 接入纯色图与全覆盖蒙版，预览自动选择的拼接模式。

示例节点　[Auto Patch](docs-cn/ports-01.md#node-2)

![自动选择拼接模式](docs-cn/art/node-002.svg)

</details>

<details>
<summary>将参考手袋替换到原图中</summary>

![将参考手袋替换到原图中](image/v3_object_replacement.png)

</details>

## ComfyUI 工作流

[自动选择拼接模式 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/048-context-patch-mode.json)

预览文本应包含 `patch_bottom`。

[用上下文窗口修复局部区域 · JSON](image/context%20window%20inpaint.json)

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-in-context-lora-utils-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Concatenate Context Window`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-in-context-lora-utils-offline

Offline-ready, memory-guarded repackaging of [Comfyui-In-Context-Lora-Utils](https://github.com/lrzjason/Comfyui-In-Context-Lora-Utils) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`9` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
