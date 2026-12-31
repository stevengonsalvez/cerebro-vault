---
login: "TwelveNights"
name: null
discovered_via: "fanout"
discovered_via_all:
  - "fanout"
provenance_repos:
  - "addyosmani/agent-skills"
admitted: true
low_n: false
repos_populated: true
generated_at: "2026-12-31T07:07:24.367357+00:00"
provenance:
  - "dae9f02535f7c22f"
pushes_per_week: [10, 22, 41, 26, 2, 6, 7, 14, 3, 2, 11, 6, 0]
windows:
  "7d":
    pushes: 0
    distinct_repos: 0
    active_days: 0
    repos_not_owned: 0
    not_owned_basenames: 0
    not_owned_owners: 0
  "30d":
    pushes: 21
    distinct_repos: 11
    active_days: 10
    repos_not_owned: 1
    not_owned_basenames: 1
    not_owned_owners: 1
  "90d":
    pushes: 150
    distinct_repos: 25
    active_days: 50
    repos_not_owned: 3
    not_owned_basenames: 3
    not_owned_owners: 3
automation:
  state: "clear"
  push_per_day: 3.0000
  repo_per_active_day: 0.5000
  not_owned_ratio: 0.1200
  basename_concentration: 0.0400
  shapes: []
  shape_evidence: []
  cleared_by: null
  cleared_on: null
  fork_provenance: null
  prefilter: "rest_verified"
facets:
  "7d":
    pushes: 0
    distinct_repos: 0
    pushes_per_repo: 0.0000
    active_days: 0
    repos_not_owned: 0
    not_owned_basenames: 0
    not_owned_owners: 0
  "30d":
    pushes: 21
    distinct_repos: 11
    pushes_per_repo: 1.9091
    active_days: 10
    repos_not_owned: 1
    not_owned_basenames: 1
    not_owned_owners: 1
  "90d":
    pushes: 150
    distinct_repos: 25
    pushes_per_repo: 6.0000
    active_days: 50
    repos_not_owned: 3
    not_owned_basenames: 3
    not_owned_owners: 3
reasons:
  - "provenance: 1 vault signal(s) — pass"
  - "activity: 50 active days in 90d — pass"
  - "automation: clear — pass"
repos:
  - name: "Hunyuan3D-2.1-rocm"
    title: "Hunyuan3D-2.1-rocm"
    description: "Hunyuan3D-2.1 image-to-3D with PBR textures on AMD GPUs (ROCm, Linux and Windows): no CUDA/C++ extensions or Blender, texturing fits 16 GB"
    language: "Python"
    topics:
      - "3d-generation"
      - "amd"
      - "amd-gpu"
      - "diffusers"
      - "game-assets"
      - "generative-ai"
      - "hunyuan3d"
      - "image-to-3d"
      - "mesh-generation"
      - "pbr"
      - "pytorch"
      - "radeon"
      - "rocm"
      - "sageattention"
      - "texturing"
      - "windows"
    stars_fact: 1
    first_seen: null
    last_push: "2026-11-14"
  - name: "ComfyUI-3D-rocm"
    title: "ComfyUI-3D-rocm"
    description: "Image & sketch to PBR-textured 3D in ComfyUI on AMD GPUs (ROCm, Windows + Linux): TripoSG/Scribble, TripoSR, Step1X, Hunyuan3D-2.1 Paint, plus TRELLIS.2 & Pixal3D workflows — no CUDA extensions"
    language: "Python"
    topics:
      - "3d-generation"
      - "amd"
      - "amd-gpu"
      - "comfyui"
      - "comfyui-custom-nodes"
      - "comfyui-nodes"
      - "game-assets"
      - "gltf"
      - "hunyuan3d"
      - "image-to-3d"
      - "linux"
      - "pbr-texture"
      - "radeon"
      - "rocm"
      - "sketch-to-3d"
      - "step1x-3d"
      - "trellis"
      - "triposg"
      - "triposr"
      - "windows"
    stars_fact: 8
    first_seen: null
    last_push: "2026-12-19"
  - name: "sops-age-agent"
    title: "sops-age-agent"
    description: "Cross-platform, zero-dependency RAM-only TTL key cache daemon for SOPS SOPS_AGE_KEY_CMD (Windows Named Pipes & Unix sockets)"
    language: "Go"
    topics:
      - "1password"
      - "age"
      - "cli"
      - "devops"
      - "golang"
      - "secrets"
      - "security"
      - "sops"
      - "windows"
    stars_fact: 0
    first_seen: null
    last_push: "2026-12-19"
  - name: "nunchaku-rocm"
    title: "nunchaku-rocm"
    description: "Quant ROCm (nunchaku-rocm) — 4-bit SVDQuant & calibrated INT4 diffusion on AMD Radeon & Instinct (ROCm/Triton): FLUX.1/2/3 [klein], Qwen-Image/2.1, Z-Image, SDXL, LoRA, offline INT4 calibration & ComfyUI nodes"
    language: "Python"
    topics:
      - "4-bit"
      - "amd"
      - "amd-gpu"
      - "comfyui"
      - "diffusion-models"
      - "flux"
      - "int4"
      - "lora"
      - "nunchaku"
      - "pytorch"
      - "quant-rocm"
      - "quantization"
      - "qwen-image"
      - "radeon"
      - "rocm"
      - "sdxl"
      - "svdquant"
      - "text-to-image"
      - "triton"
      - "z-image"
    stars_fact: 2
    first_seen: null
    last_push: "2026-12-15"
  - name: "ComfyUI-nunchaku-rocm"
    title: "ComfyUI-nunchaku-rocm"
    description: "Quant ROCm (formerly Nunchaku ROCm) — ComfyUI nodes for 4-bit SVDQuant & calibrated INT4 models on AMD GPUs: FLUX.1/2/3 [klein], Qwen-Image/2.1, Z-Image, SDXL, LoRA & image editing"
    language: "Python"
    topics:
      - "4-bit"
      - "amd"
      - "amd-gpu"
      - "comfyui"
      - "comfyui-custom-nodes"
      - "comfyui-nodes"
      - "diffusion-models"
      - "flux"
      - "image-editing"
      - "int4"
      - "lora"
      - "nunchaku"
      - "quant-rocm"
      - "quantization"
      - "qwen-image"
      - "radeon"
      - "rocm"
      - "sdxl"
      - "svdquant"
      - "z-image"
    stars_fact: 1
    first_seen: null
    last_push: "2026-12-19"
  - name: "terraform-provider-hikvision"
    title: "terraform-provider-hikvision"
    description: "OpenTofu / Terraform provider for declaratively managing Hikvision NVRs and IP cameras via ISAPI"
    language: "Go"
    topics:
      - "cctv"
      - "go"
      - "hikvision"
      - "homelab"
      - "infrastructure-as-code"
      - "ip-camera"
      - "isapi"
      - "nvr"
      - "opentofu"
      - "opentofu-provider"
      - "terraform"
      - "terraform-provider"
    stars_fact: 0
    first_seen: null
    last_push: "2026-12-15"
---

# TwelveNights

150 pushes across 25 repositories on 50 active days in the last 90 days of public GitHub push activity.

https://github.com/TwelveNights
