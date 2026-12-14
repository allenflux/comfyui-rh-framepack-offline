# ComfyUI RH FramePack

用 FramePack 或 FramePack F1 将参考图片和文字描述生成视频帧。可指定片段时长，并将输出的帧率一并传给视频合成节点。

[节点索引](#catalog)　·　[打包说明](PACKAGING.md)　·　[原版说明](#original)

## 使用示例

```mermaid
flowchart LR
    A["输入参考图与描述"] --> B["指定视频时长"] --> C["设置采样步数并生成"] --> D["按输出帧率合成视频"]
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style D fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

## 安装与定位

接口参考版本 **1.0.5**　·　**2** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

在已配置对应 Registry 的 ComfyUI 环境中，使用以下命令安装指定版本。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-rh-framepack-offline@1.0.5 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **RunningHub FramePack**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。蓝色表示必填项，橙色表示可选项，绿色表示输出。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [RunningHub FramePack](#node-1) | `RunningHub_FramePack` | 7 / 1 | `IMAGE` · `FLOAT` |
| [RunningHub FramePack F1](#node-2) | `RunningHub_FramePack_F1` | 9 / 1 | `IMAGE` · `FLOAT` |

<a name="node-1"></a>

### RunningHub FramePack

工作流标识 `RunningHub_FramePack`　·　菜单 `Runninghub/FramePack`

```mermaid
flowchart LR
    N["RunningHub FramePack"]
    A["ref_image · IMAGE<br/>prompt · STRING<br/>total_second_length · INT<br/>seed · INT<br/>另有 3 项"] -->|必填| N
    B["end_image · IMAGE"] -->|可选| N
    N -->|输出| Z["frames · IMAGE<br/>fps · FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

<a name="node-2"></a>

### RunningHub FramePack F1

工作流标识 `RunningHub_FramePack_F1`　·　菜单 `Runninghub/FramePack`

```mermaid
flowchart LR
    N["RunningHub FramePack F1"]
    A["ref_image · IMAGE<br/>prompt · STRING<br/>total_second_length · INT<br/>fps · INT<br/>另有 5 项"] -->|必填| N
    B["n_prompt · STRING"] -->|可选| N
    N -->|输出| Z["frames · IMAGE<br/>fps · FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

<a name="original"></a>

## 原版说明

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
