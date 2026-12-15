# RH FramePack

简体中文 · [English](README.en.md)

## 简介

用 FramePack 或 FramePack F1 将参考图片和文字描述生成视频帧。

**主要功能**

- 可选择 FramePack 或 FramePack F1
- 支持指定片段时长、采样步数和可选尾帧
- 分别输出视频帧和播放帧率

<a name="catalog"></a>

[查看全部 2 个节点及接线图](#ports)

## 示例

<details>
<summary>将参考图生成视频片段</summary>

相关节点　[RunningHub FramePack](#node-1)

![将参考图生成视频片段](docs-cn/art/workflow.svg)

![RunningHub FramePack 接线图](docs-cn/art/node-001.svg)

</details>

## ComfyUI 工作流

在画布上添加 [RunningHub FramePack](#node-1)。

将参考图和文字描述接入视频生成节点，设定片段时长与采样步数。合成视频时一并接入节点返回的帧率，让播放速度与生成设置一致。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-rh-framepack-offline@1.0.5 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `RunningHub FramePack`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>RunningHub FramePack</summary>

工作流标识 `RunningHub_FramePack`　·　菜单 `Runninghub/FramePack`

![RunningHub FramePack · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `ref_image` | `IMAGE` | 图像批次 |
| 必填 | `prompt` | `STRING` | 文本 |
| 必填 | `total_second_length` | `INT` | 1 ～ 120 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `steps` | `INT` | 1 ～ 100 |
| 必填 | `use_teacache` | `BOOLEAN` | 布尔值 |
| 必填 | `upscale` | `FLOAT` | 0.1 ～ 2.0 |
| 可选 | `end_image` | `IMAGE` | 图像批次 |
| 输出 1 | `frames` | `IMAGE` | 图像批次 |
| 输出 2 | `fps` | `FLOAT` | 浮点数 |

可作为工作流执行终点。

</details>

<a name="node-2"></a>

<details>
<summary>RunningHub FramePack F1</summary>

工作流标识 `RunningHub_FramePack_F1`　·　菜单 `Runninghub/FramePack`

![RunningHub FramePack F1 · 接线图](docs-cn/art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `ref_image` | `IMAGE` | 图像批次 |
| 必填 | `prompt` | `STRING` | 文本 |
| 必填 | `total_second_length` | `INT` | 1 ～ 120 |
| 必填 | `fps` | `INT` | 1 ～ 60 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `steps` | `INT` | 1 ～ 100 |
| 必填 | `gs` | `FLOAT` | 1.0 ～ 32.0 |
| 必填 | `use_teacache` | `BOOLEAN` | 布尔值 |
| 必填 | `upscale` | `FLOAT` | 0.1 ～ 2.0 |
| 可选 | `n_prompt` | `STRING` | 文本 |
| 输出 1 | `frames` | `IMAGE` | 图像批次 |
| 输出 2 | `fps` | `FLOAT` | 浮点数 |

可作为工作流执行终点。

</details>

---

[打包说明](PACKAGING.md)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-rh-framepack-offline

Offline-ready, memory-guarded repackaging of [ComfyUI_RH_FramePack](https://github.com/HM-RunningHub/ComfyUI_RH_FramePack) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`15` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `16` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `7` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
