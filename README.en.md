# RH FramePack

[简体中文](README.md) · English

## About

Generate video frames from an image and prompt with FramePack or FramePack F1. Use the returned frame rate to assemble the clip.

**Features**

- Choose FramePack or FramePack F1
- Set clip duration and sampling steps with an optional end frame
- Retrieve video frames and playback rate separately

<a name="catalog"></a>

[Browse all 2 nodes and wiring diagrams](#ports)

## Examples

<details>
<summary>Turn a reference image into a clip</summary>

Nodes · [RunningHub FramePack](#node-1)

![Turn a reference image into a clip (Chinese diagram)](docs-cn/art/workflow.svg)

![RunningHub FramePack wiring diagram](docs-cn/art/node-001.svg)

</details>

## ComfyUI workflow

Start with [RunningHub FramePack](#node-1).

1. Provide an image and prompt.
2. Choose the clip duration.
3. Set sampling steps and generate.
4. Assemble at the returned frame rate.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-rh-framepack-offline@1.0.5 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `RunningHub FramePack`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>RunningHub FramePack</summary>

Workflow ID `RunningHub_FramePack` · Menu `Runninghub/FramePack`

![RunningHub FramePack · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `ref_image` | `IMAGE` | Image batch |
| Required | `prompt` | `STRING` | Text |
| Required | `total_second_length` | `INT` | 1 to 120 |
| Required | `seed` | `INT` | Integer |
| Required | `steps` | `INT` | 1 to 100 |
| Required | `use_teacache` | `BOOLEAN` | Boolean |
| Required | `upscale` | `FLOAT` | 0.1 to 2.0 |
| Optional | `end_image` | `IMAGE` | Image batch |
| Output 1 | `frames` | `IMAGE` | Image batch |
| Output 2 | `fps` | `FLOAT` | Float |

This node can serve as a workflow output.

</details>

<a name="node-2"></a>

<details>
<summary>RunningHub FramePack F1</summary>

Workflow ID `RunningHub_FramePack_F1` · Menu `Runninghub/FramePack`

![RunningHub FramePack F1 · wiring diagram](docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `ref_image` | `IMAGE` | Image batch |
| Required | `prompt` | `STRING` | Text |
| Required | `total_second_length` | `INT` | 1 to 120 |
| Required | `fps` | `INT` | 1 to 60 |
| Required | `seed` | `INT` | Integer |
| Required | `steps` | `INT` | 1 to 100 |
| Required | `gs` | `FLOAT` | 1.0 to 32.0 |
| Required | `use_teacache` | `BOOLEAN` | Boolean |
| Required | `upscale` | `FLOAT` | 0.1 to 2.0 |
| Optional | `n_prompt` | `STRING` | Text |
| Output 1 | `frames` | `IMAGE` | Image batch |
| Output 2 | `fps` | `FLOAT` | Float |

This node can serve as a workflow output.

</details>

---

[Packaging](PACKAGING.md) · [Original documentation](README.md#original)
