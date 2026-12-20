# MiniMax H3 PrefixStream Ref2VA v1.3 Hellrazaa Edition

An editable ComfyUI workflow for MiniMax H3 reference-to-video generation and clip continuation. It combines a Ref2VA generation path with PrefixStream clip bins, masked audiovisual continuation, context-aware preview decoding, and lineage export.

This repository contains a workflow configuration, not model weights or custom-node source code.

![PrefixStream clip bin and branching interface](prefixstream.jpg)



## Highlights

- Generate a first clip from a reference image and prompt.
- Save clips to a PrefixStream bin, then continue or branch from an earlier clip.
- Carry video and audio context into masked audiovisual continuation.
- Review clips with context-aware preview decoding and export a selected lineage.
- Connect up to six image slots, three audio slots, four optional RefMod picker slots, and two optional video inputs. Only Image 0 is active in the shared copy; other media inputs are bypassed.
- Start from the included 16:9, 1 MP, 24 fps configuration. The saved sampler is Euler with a beta schedule and 6 steps; the saved continuation context is 39 frames. Adjust these settings for your models and target output.

## Requirements

- [ComfyUI](https://github.com/Comfy-Org/ComfyUI) with native MiniMax H3 nodes
- [ComfyUI-MiniMaxH3-PrefixStream](https://github.com/knoic/ComfyUI-MiniMaxH3-PrefixStream)
- [ComfyUI-H3RefModPicker](https://github.com/FranckyB/ComfyUI-H3RefModPicker) for the optional RefMod inputs
- ComfyUI-VideoHelperSuite, ComfyUI-KJNodes, rgthree-comfy, and ComfyUI-H3-Text-Encoders

The workflow currently selects these local model filenames. Choose your installed compatible files if your names differ:

| Model folder | Selected filename |
| --- | --- |
| `models/diffusion_models` | `Minimax-H3-Hybrid-DMAD-PDMD_w6a8_g32.safetensors` |
| `models/text_encoders` | `qwen3.5_9b_int8_convrot.safetensors` |
| `models/vae` | `minimax_h3_sol_vae_int8_convrot.safetensors` and `minimax_h3_audio_vae_fp32.safetensors` |
| `models/loras` | `pika_h3_flex_turbo_8step_hd_ref2va.safetensors` |
| `models/vae_approx` | `taeh3.safetensors` for previews |

## First run

1. Drag [`MiniMaxH3_PrefixStream_ref2va_V1.3.json`](MiniMaxH3_PrefixStream_ref2va_V1.3.json) into ComfyUI.
2. Install any missing custom nodes reported by ComfyUI.
3. Select your reference image in **Load Image 0** and choose your installed model files in the loader nodes.
4. Replace the example text in **Input Text (Prompt)** with your scene and reference instructions.
5. Set the same project name in the Clip Bin Tree Picker and Clip Bin Saver.
6. Generate a first clip, review it, then continue or branch from the clip bin. Use the lineage export path for the final sequence.

The shared JSON has been cleared of personal reference media, RefMod selections, source video, saved previews, and project history. It does not include media, model weights, RefMods, or a sample render. Supply your own assets and observe their licenses.

## Credits

**Credit:** PrefixStream was created by [knoic](https://github.com/knoic/ComfyUI-MiniMaxH3-PrefixStream). These features are assembled into this Ref2VA workflow configuration using knoic’s custom nodes.

Special thanks to the following contributors and open-source projects for their inspiration and reference:

- [@FrancescoSaverioZuppichini](https://github.com/FrancescoSaverioZuppichini) — In [Issue #3](https://github.com/knoic/ComfyUI-MiniMaxH3-PrefixStream/issues/3), he accurately pointed out the seams and redundant modules in segmented VAE decoding, and proposed the core optimization idea of **single continuous decoding after multi-window latent splicing.**
- [ComfyUI-H3-Motion-Context](https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context) (H3 spatiotemporal periodic grid alignment and 5/3 audio-visual ratio)
- [Herrgotts-H3-Infinite-Continuation-Suite](https://github.com/HerrgottMargott/Herrgotts-H3-Infinite-Continuation-Suite) (Native Masked AV Native Dual-Stream Masking Approach)
- [sfumato-ai/tela](https://github.com/sfumato-ai/tela) (Reference for Multi-Window Continuous Decoding and BigVGAN Block-Based Halo Audio Decoding)
