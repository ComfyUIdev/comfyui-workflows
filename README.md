# comfyui-workflows

## Flux.2 Klein 9B reference edit

[workflows/flux2-klein-9b-reference-edit.json](workflows/flux2-klein-9b-reference-edit.json) — Flux.2 Klein 9B image reference/edit workflow.

**Models**

- `Flux2-Klein-9B-True-v2-mxfp8mixed.safetensors` (UNET)
- `qwen_3_8b_fp8mixed.safetensors` (CLIP)
- `flux2-vae.safetensors` (VAE)

**Custom nodes**

- KJNodes — `ImageResizeKJv2`
- ComfyUI-Easy-Use — `easy imageColorMatch`
