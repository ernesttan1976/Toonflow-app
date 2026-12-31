# Toonflow AI Workflow Guide

## Overview

Toonflow contains an LLM-powered production agent, separate image and video generation nodes, and a structured 3D previs environment called TrumanMap.

The agent is an orchestrator. It does not replace image or video models. It interprets the user's request, reads the current project, selects tools, edits the canvas or 3D scene, invokes media models when authorized, and verifies the result.

```text
User request
    -> text/reasoning model
    -> project, canvas, stage, file, and media tools
    -> generated media or scene changes
```

## Main Components

| Component | Responsibility | Main location |
| --- | --- | --- |
| Main Agent | General project and production orchestration | `apps/server/src/agent/` |
| Canvas Tool | Reads and edits the node graph | `packages/tools/canvas/` |
| Image Generation Node | Generates images from prompts and references | `packages/nodes/imageGenerationNode/` |
| Video Generation Node | Generates videos from text, images, videos, audio, and frame references | `packages/nodes/videoGenerationNode/` |
| TrumanMap | Builds and previews a structured 3D scene and shot timeline | `packages/nodes/trumanMap/` |
| Skills | Production methods and workflow instructions | `packages/skills/` |
| Provider Layer | Converts generic media requests into provider API calls | `packages/providers/`, `apps/server/src/utils/media/` |

## The Built-In Agent

The general agent is implemented in `apps/server/src/agent/runtime/index.ts`. It uses a configured text/reasoning model through `@earendil-works/pi-coding-agent`.

The agent can:

- Read and write workspace files.
- Inspect canvases, nodes, ports, and connections.
- Add, move, rename, connect, and delete canvas nodes.
- Discover and call functions exposed by installed nodes.
- Generate images, videos, and audio through media tools.
- Run approved tools such as FFmpeg, browser automation, sandbox code, MCP tools, or plugins where the runtime allows them.
- Load production skills and project instructions.
- Ask the user questions and request approval before resource-consuming generation.
- Use plans, sub-agents, agent teams, memory, goals, and scheduled automations.

The agent's model is a text/reasoning model. Image, video, and audio models are separate capabilities exposed through tools.

## Agent Context

Before a run, Toonflow builds context from:

- The current user message.
- Workspace files and attachments.
- Workspace `AGENTS.md`.
- Global `AGENTS.md` and optional long-term memory.
- Available skills.
- Available tools.
- Current canvas context.
- Runtime and platform information.

This assembly is handled primarily by `apps/server/src/agent/runtime/resources.ts` and `apps/server/src/agent/runtime/prompt.ts`.

The default prompt instructs the agent to inspect real state before acting, avoid guessing IDs and ports, distinguish started work from completed work, and keep the user informed without claiming results it has not verified.

## Canvas Agent

The canvas tool is implemented in `packages/tools/canvas/src/index.ts`.

Its normal workflow is:

1. Inspect the current canvas.
2. Find the relevant nodes.
3. Read actual node ports and available node functions.
4. Add or modify nodes.
5. Connect real ports using returned IDs.
6. Call node-specific functions.
7. Re-read affected nodes and edges to verify the result.

The agent must not directly edit canvas JSON to bypass canvas operations. Node-specific functions are discovered dynamically through `getNodeTools` and called through `nodeTools`.

The canvas skill is documented in `packages/skills/canvas/SKILL.md`.

## Generation Approval

Before image, video, or audio generation, the agent is expected to present an actionable generation plan containing:

- The object or shot to generate.
- The number of generations.
- The selected model.
- Resolution, duration, and aspect ratio.
- The full prompt.
- Reference inputs.
- A cost estimate when available.

It then uses `askUser`, or asks directly when that tool is unavailable, before starting paid or resource-consuming generation. Preparing nodes and prompts is separate from actually submitting a generation task.

## Image Generation

The image-generation node is implemented in `packages/nodes/imageGenerationNode/src/index.vue`.

It accepts:

```text
Input:  IMAGE, STRING
Output: IMAGE
```

It builds a generic image request containing:

- Prompt text.
- Selected image model.
- Size and aspect ratio.
- Model-specific options.
- Reference images.
- Optional inpainting information.

Image generation is used for characters, environments, storyboard frames, concept art, variations, inpainting, lighting changes, multi-angle images, and panoramas.

The node's output can be connected to the video-generation node as an image reference.

## Video Generation

The video-generation node is implemented in `packages/nodes/videoGenerationNode/src/index.vue`.

It accepts:

```text
Input:  IMAGE, VIDEO, AUDIO, STRING
Output: VIDEO
```

The supported mode is declared by the selected provider model. The shared provider types support modes including:

- `text`: text-to-video.
- `singleImage`: one-image-to-video.
- `startEndRequired`: first and last frames are required.
- `startFrameOptional` and `endFrameOptional`.
- Mixed image, video, and audio references.

For frame modes, the first two image references are mapped to `firstFrame` and `lastFrame`. For ordinary reference modes, images, videos, and audio are passed as separate reference arrays with a preserved reference order.

The video node also supports retaking selected portions of an existing video. Retake mode extracts selected clips, submits them to the video model, then splices the generated results back into the original video.

## Provider and Server Flow

Frontend generation nodes do not call model providers directly.

```text
Generation node
    -> useNodeGeneration
    -> server media generation service
    -> configured provider adapter
    -> provider.generateImage or provider.generateVideo
```

The generic provider contract is defined in `packages/providers/core/types.d.ts`. Providers may implement:

```ts
generateImage?
generateVideo?
generateAudio?
processMedia?
resumeTask?
```

The server selects the correct method in `apps/server/src/utils/media/generation.ts`, prepares workspace references, handles task recovery, and stores generated results in the workspace.

## TrumanMap 3D Stage

TrumanMap is a structured 3D previs and shot-planning system, not an image or video model.

Its scene document contains:

- 3D objects and assets.
- Object transforms and visibility.
- Cameras and camera shots.
- Performance tracks and character movement.
- Terrain.
- Atmosphere, lighting, time, and weather.
- Film format and timeline data.

The data structure is defined in `packages/nodes/trumanMap/src/sceneDocument.ts`.

The stage is used for:

- Set blocking.
- Character placement.
- Performance blocking.
- Camera placement and movement.
- Shot timing.
- Script-based previs.
- Composition and continuity checks.
- Rendered reference material.
- Final 3D-style previs output.

## TrumanMap Agent

TrumanMap contains a specialized agent for modifying the 3D scene. Its implementation is connected from `packages/nodes/trumanMap/src/index.vue` and uses stage-specific tools created by the scene tooling layer.

It uses a text/reasoning model to decide which scene operations to perform. It can:

- Build or modify sets.
- Add and arrange assets.
- Direct character movement.
- Create performances.
- Create and modify cameras.
- Create and edit shots.
- Work from scripts and dialogue.
- Inspect rendered stage observations.
- Save validated scene revisions.

It does not use an image or video generation model to create the 3D scene. The scene is modified as structured data and rendered by the Three.js/WebGL stage.

Requests are routed between scene-building and performance/camera tools by `packages/nodes/trumanMap/src/stageRouting.ts`.

## Stage Observation Versus Generation

TrumanMap can render an image of the current stage and provide it to the text agent as visual evidence. That means:

```text
"Here is what the current stage looks like."
```

It does not mean:

```text
"Generate a new image from this."
```

The observation is used to verify placement, framing, blocking, visibility, and scene changes.

## Stage Export

The stage can export:

### Still images

- First frame.
- Last frame.
- Per-shot sprite sheets.
- Whole-scene contact sheets and sprite sheets.

### Videos

- Color/previs video.
- NormWire video.
- Line-art video.
- Depth video.

The export definitions are in `packages/nodes/trumanMap/src/exportBundle.ts`. Frame-by-frame rendering is implemented in `packages/nodes/trumanMap/src/exportRender.ts` and coordinated by `sceneStudio.vue`.

## Stage-to-Canvas Bridge

When exporting to the canvas, TrumanMap creates ordinary image or video nodes with populated outputs:

```text
Stage still  -> image node output
Stage video  -> video node output
```

This bridge is implemented in `packages/nodes/trumanMap/src/index.vue`.

The exports are not automatically sent to a video model. After export, the user or canvas agent can connect them to image-generation or video-generation nodes as references.

## Practical Stage Workflows

### Direct 3D previs

```text
Script or prompt
    -> TrumanMap agent
    -> 3D scene, performance, and camera shots
    -> stage render
    -> final previs video
```

### Stage-guided image-to-video

```text
3D stage
    -> export a frame
    -> image reference for video-generation node
    -> I2V model
    -> generated video
```

### Stage-guided video reference

```text
3D stage
    -> export a color, depth, line-art, or NormWire video
    -> video-generation node reference
    -> video model supporting video references
    -> restyled or reinterpreted video
```

### Text-to-video exploration

```text
Prompt only
    -> video-generation node in text mode
    -> generated video
```

This does not use the stage's exact composition unless a stage image or video is also supplied as a reference.

## Video Processing Is Separate

The video node also contains non-generative media processing tools such as trimming, tracking, subtitle repair, object erasing, interpolation, upscaling, reframing, and background blur.

These operations are not video generation-model calls. They are implemented through local processing and FFmpeg-related services, including:

- `packages/nodes/videoNode/`
- `apps/server/src/routes/localModels/processVideo.ts`

Likewise, local image processing includes upscaling, normal-map creation, line-art conversion, masks, and hand-pose extraction. These are distinct from image generation.

## Final Mental Model

```text
Text model / Agent
    = understands intent and coordinates work

Canvas tools
    = build and inspect the node workflow

TrumanMap
    = structured 3D staging, performance, camera, and previs

Image models
    = create or transform still images

Video models
    = create or transform video from text and references

Local media tools
    = process existing images and videos
```

The 3D stage is therefore a source of controlled layout, camera, motion, frames, and reference videos. It is not itself an image-to-video model, and it is not automatically connected to one. The built-in agent is the layer that coordinates the stage, canvas, media models, and production rules.
