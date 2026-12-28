# Awesome Vision-Language-Action Models

**Website directory:** [Browse on RoboGoGoGo](https://robogogogo.com/resource/robovla/).

A curated guide to vision-language-action (VLA) models for robotics: language-conditioned action prediction, released checkpoints, fine-tuning methods and inference interfaces.

**32 curated projects and resources.** [PointmapVLA review, December 28, 2026](reviews/2026-12-28.md). The [December 22, 2026 review](reviews/2026-12-22.md) examines how Datum-4B learns robot commands from scripted demonstrations. Earlier reviews cover [six studies of robot learning and transfer](reviews/2026-12-19.md), the [initial catalog](reviews/2026-12-17.md) and its [second round](reviews/2026-12-17-round-2.md). See the [pinned sources](reviews/sources.json) for exact revisions.

The focus is the connection from images and instructions to robot actions. General vision-language models without an action interface belong elsewhere. World-model planning and joint future/action prediction are covered in RoboWMA; overlapping methods may be cross-linked. Released weights, training code and evaluation recipes are distinct artifacts.

**Contributions welcome:** [Suggest a resource or correction](CONTRIBUTING.md), open an issue, or submit a pull request. Small fixes are useful contributions.

## Contents

- [Model families and released policies](#model-families-and-released-policies)
- [Adaptation and language-conditioned implementations](#adaptation-and-language-conditioned-implementations)
- [Related generalist language-conditioned policies](#related-generalist-language-conditioned-policies)
- [Spatial grounding and action representations](#spatial-grounding-and-action-representations)
- [Dual-system and hierarchical policies](#dual-system-and-hierarchical-policies)
- [Training implementations and compact backbones](#training-implementations-and-compact-backbones)
- [Model families with noncommercial terms](#model-families-with-noncommercial-terms)
- [Choosing a resource](#choosing-a-resource)
- [Related directories](#related-directories)
- [Review and licensing](#review-and-licensing)

## Model families and released policies

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [CogACT](https://github.com/microsoft/CogACT) | Componentized VLA with a vision-language cognition backbone and diffusion action module. | Code, checkpoint links, SimplerEnv evaluation and a server/client deployment example; retain source-dataset action normalization. [MIT code](https://github.com/microsoft/CogACT/blob/b174a1b86deedfab4d198d935207e7bb0527994e/LICENSE). |
| [Datum-4B](https://github.com/bennidict23/Datum-4B) | Learns from scripted LIBERO demonstrations to turn two camera views, robot state and instructions into JSON commands for the arm and gripper. | [Paper](https://arxiv.org/abs/2612.35146v1), [Apache 2.0 code](https://github.com/bennidict23/Datum-4B/blob/e54223a0f1c68b2d1924039c390d9fe511d30624/LICENSE), [supervised](https://huggingface.co/benni23/Datum-4B-SFT/blob/1c1cc38956bcbc6b1d5d2d1cec645e5de7527ad7/README.md) and [RL](https://huggingface.co/benni23/Datum-4B-RL/blob/841a28cbcf8b6f4a3d45ef74a111e619263945a7/README.md) checkpoints with Apache 2.0 weights. |
| [EgoCraft](https://github.com/AgibotTech/EgoCraft) | Learns actions and future visual features from first-person human video and robot demonstrations. | [Paper](https://arxiv.org/abs/2612.29351v1), [Apache-2.0 code](https://github.com/AgibotTech/EgoCraft/blob/70dc39e8a8e05c2320e3fea0a7d82e8f571aa155/LICENSE) and [4B base checkpoint](https://huggingface.co/agibot-world/EgoCraft-4B-Base/blob/d3e41e7437c20d124cf6ac7aa08057c38c8fed5c/README.md) for fine-tuning. The card leaves weight terms unspecified. |
| [InternVLA-M1](https://github.com/InternRobotics/InternVLA-M1) | Spatially guided training framework with separate language and action heads. | MIT code; the reviewed [main checkpoint card](https://huggingface.co/InternRobotics/InternVLA-M1) declares CC BY-NC-SA 4.0 weights. Inspect task-specific checkpoint terms. [MIT code](https://github.com/InternRobotics/InternVLA-M1/blob/7f42cf279a3b15d79507b632d37921f5f2f073ba/LICENSE). |
| [Isaac GR00T](https://github.com/NVIDIA/Isaac-GR00T) | Humanoid-oriented action models with embodiment interfaces and fine-tuning workflows. | Code and publisher checkpoint links; model weights use separate NVIDIA terms and dependencies can require gated access. [Apache-2.0 code](https://github.com/NVIDIA/Isaac-GR00T/blob/83485ee431d67abd90f3d7032e917df368bef05f/LICENSE). |
| [LingBot-VLA](https://github.com/Robbyant/lingbot-vla) | Vision-language-action model with depth and non-depth variants and robot-specific post-training. | Publisher weights and LeRobot v3 post-training paths; depth models require additional geometry/depth components and the matching observation schema. [Apache-2.0 source](https://github.com/Robbyant/lingbot-vla/blob/4eb34b7693a0565c67433f8fac9c59a2e67eb60b/LICENSE). |
| [Magma](https://github.com/microsoft/Magma) | Multimodal agent foundation model with robot-action and digital-interaction evaluation paths. | Released checkpoint, inference/training paths and robot evaluation examples; digital UI actions and robot motor actions use different interfaces. [MIT source](https://github.com/microsoft/Magma/blob/e373780359f99d09344a8399afe8a818d81ac4e0/LICENSE). |
| [MolmoAct2](https://github.com/allenai/molmoact2) | Action-reasoning models joining visual-language representations to a continuous action expert. | Base and robot/benchmark-specific checkpoint links; select the matching embodiment and inspect each model card. [Apache-2.0 code](https://github.com/allenai/molmoact2/blob/6070080a20321b4f498ab30f28e1d09ac465edb7/LICENSE). |
| [openpi](https://github.com/Physical-Intelligence/openpi) | Training, adaptation and inference for the Physical Intelligence pi model family. | Base checkpoints and example policies; camera/state/action bindings and checkpoint-specific terms remain part of deployment. [Apache-2.0 code](https://github.com/Physical-Intelligence/openpi/blob/215abfb217dbac7d5f1273282331b9b1866c0479/LICENSE). |
| [OpenVLA](https://github.com/openvla/openvla) | Open vision-language-action model with pretraining, fine-tuning and inference examples. | Released checkpoints; underlying Llama/base-model terms can apply independently of the source license. [MIT code](https://github.com/openvla/openvla/blob/c8f03f48af692657d3060c19588038c7220e9af9/LICENSE). |
| [RDT](https://github.com/thu-ml/RoboticsDiffusionTransformer) | Language-conditioned diffusion-transformer robot policies using multi-view observations and action chunks. | Pretrained checkpoints and fine-tuning code; review backbone terms and target-robot action adapters. [MIT code](https://github.com/thu-ml/RoboticsDiffusionTransformer/blob/cd79363a1387e8f81c7724d070ef7e45fd23150f/LICENSE). |
| [SmolVLA through LeRobot](https://github.com/huggingface/lerobot) | Compact vision-language-action policy and training/inference integration in the LeRobot framework. | See the [SmolVLA model card](https://huggingface.co/lerobot/smolvla_base); other LeRobot policies are not all VLAs. [Apache-2.0 code](https://github.com/huggingface/lerobot/blob/f77ac0d4368bc95c0fe02804dd6b75d2b2a5de69/LICENSE). |
| [UniVLA](https://github.com/OpenDriveLab/UniVLA) | VLA adaptation using latent actions learned from video and task-centric fine-tuning. | Latent-action/model checkpoints and evaluation recipes; distinguish pretraining stages from a robot-ready policy. [Apache-2.0 code](https://github.com/OpenDriveLab/UniVLA/blob/0ab9e9dd3074ffa14fdd1a00aa2aa84e4f8e1352/LICENSE). |
| [X-VLA](https://github.com/2toinf/X-VLA) | Soft-prompted cross-embodiment VLA with model-specific training and inference workflows. | Base and task-specific checkpoints, deployment server and evaluation clients; hardware support differs between inference, training and simulator clients. [Apache-2.0 code](https://github.com/2toinf/X-VLA/blob/e43cebae92628eb667f4c8b273bffd85e0127c0f/LICENSE). |

## Adaptation and language-conditioned implementations

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [ActiveAlign](https://arxiv.org/abs/2610.23378v1) | Adapts manipulation policies to the views and arm positions reached after a camera move. | [Paper](https://arxiv.org/pdf/2610.23378v1) with perturbed starts across 40 LIBERO tasks. Code and checkpoints unverified. |
| [LLaVA-VLA](https://github.com/OpenHelix-Team/LLaVA-VLA) | LLaVA-based policy combining multi-view images, proprioception, language and action chunks. | Training/evaluation code and 7B/compact checkpoint links; choose the matching vision tower, base model and robot action conventions. [MIT source](https://github.com/OpenHelix-Team/LLaVA-VLA/blob/cadf9e0cc807a96810a28bfdb2e3c694c1e696da/LICENSE). |
| [OpenVLA-OFT](https://github.com/moojink/openvla-oft) | OpenVLA adaptation and action-chunk inference implementation with benchmark evaluation examples. | Fine-tuned checkpoint links; inherited OpenVLA/base-model licenses and normalization requirements still apply. [MIT code](https://github.com/moojink/openvla-oft/blob/e4287e94541f459edc4feabc4e181f537cd569a8/LICENSE). |
| [RoboFlamingo](https://github.com/RoboFlamingo/RoboFlamingo) | Fine-tunes pretrained vision-language backbones for language-conditioned robot manipulation. | Publisher checkpoint links; vision/language backbones and CALVIN evaluation dependencies have separate requirements. [MIT code](https://github.com/RoboFlamingo/RoboFlamingo/blob/1475a07d043a62bb07ab11abfc71115bb72e2a16/LICENSE). |
| [RoboVLMs](https://github.com/Robot-VLAs/RoboVLMs) | Configurable framework for adapting multiple vision-language backbones and action heads to robot observations and demonstrations. | Training/evaluation configurations and model links; package metadata declares Apache while a root license file was not confirmed. Backbone-specific dependencies differ. [Source terms](https://github.com/Robot-VLAs/RoboVLMs); a root license file was not confirmed. |
| [VLA-Adapter](https://github.com/OpenHelix-Team/VLA-Adapter) | Compact VLA adaptation bridge with original and Pro task-policy variants. | Training and inference code, suite-specific checkpoint links, and an ALOHA deployment example; Pro and original variants require matching settings. [MIT source](https://github.com/OpenHelix-Team/VLA-Adapter/blob/23fa0c9c159e2aa04341cdd3e924f44061311060/LICENSE). |

## Related generalist language-conditioned policies

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [Octo](https://github.com/octo-models/octo) | Generalist transformer robot policy with language or goal-image conditioning and diffusion action heads. | Pretrained base/small checkpoints, fine-tuning and inference notebooks; match observation tokens, action heads, task conditioning and normalization. [MIT source](https://github.com/octo-models/octo/blob/241fb3514b7c40957a86d869fecb7c7fc353f540/LICENSE). |
| [RT-1 Robotics Transformer](https://github.com/google-research/robotics_transformer) | Language-conditioned transformer policy with image/action tokenizers and temporal action prediction. | TensorFlow SavedModel checkpoint paths for task, multi-robot and sim/real variants; the code is distinct from the later RT-2 research release. [Apache-2.0 source](https://github.com/google-research/robotics_transformer/blob/4569641b8111f3f402c32d8e24becd2a6e952ecc/LICENSE). |

## Spatial grounding and action representations

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [KA-VLA](https://arxiv.org/abs/2612.22208v1) | Encodes each arm’s joint geometry and current pose so one policy can control different robot bodies. | [Paper](https://arxiv.org/pdf/2612.22208v1) with Aloha-AgileX held out during downstream adaptation. Code and checkpoints unverified. |
| [PointmapVLA](https://github.com/DAVIAN-Robotics/PointmapVLA) | Combines RGB views with per-pixel 3D coordinates in the robot base frame to predict action sequences. | [Longer LIBERO weights](https://huggingface.co/DAVIAN-Robotics/PointmapVLA-Longer-LIBERO) and simulation evaluation scripts. [MIT code](https://github.com/DAVIAN-Robotics/PointmapVLA/blob/cbe2d2be3911a27a4428fd5830196776daf88d09/LICENSE). |
| [ReconVLA](https://github.com/OpenHelix-Team/ReconVLA) | VLA with reconstructive visual supervision for target grounding and discrete action prediction. | Source, training/evaluation instructions and model links; visual reconstruction dependencies and action checkpoints are distinct artifacts. [MIT source](https://github.com/OpenHelix-Team/ReconVLA/blob/047ccd9f3278161dcf82d731716e466e1209ef1c/LICENSE). |
| [SpatialVLA](https://github.com/SpatialVLA/SpatialVLA) | Spatially enhanced VLA using a PaliGemma backbone and spatial action tokenization. | Source, training/evaluation paths and publisher checkpoint links; README declares MIT but the linked root license was not confirmed. Review inherited Gemma terms. [Source terms](https://github.com/SpatialVLA/SpatialVLA); a root license file was not confirmed. |

## Dual-system and hierarchical policies

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [Graph2Act-VLA](https://arxiv.org/abs/2612.28606v1) | Predicts where objects should be at each stage, then uses 3D waypoints to guide short action sequences. | [Paper](https://arxiv.org/pdf/2612.28606v1) with simulation and physical Franka and AgileX trials. Code and checkpoints unverified. |
| [Native-RUA](https://github.com/WZDTHU/NativeRUA) | Generates Python subgoals from camera images and robot state. A calibrated runtime executes motions and returns observations for replanning. | [Paper](https://arxiv.org/abs/2612.28879v1), [Apache-2.0 code](https://github.com/WZDTHU/NativeRUA/blob/f312c495556b435a68de48949a8e689631d53d8e/LICENSE) and [9B LIBERO checkpoint](https://huggingface.co/Good-Fellow/NativeRUA-9B-Libero/blob/4574156a40f671f90a7bbc98a802f74a4e0c4f51/README.md). Requires matching motion primitives and camera calibration. |
| [OpenHelix](https://github.com/OpenHelix-Team/OpenHelix) | Open research implementation combining a language/vision system with a separate robot-action policy. | Source and checkpoint folder links; this community research implementation is separate from Figure’s proprietary Helix product. [MIT source](https://github.com/OpenHelix-Team/OpenHelix/blob/d88867fa56977f401a7c89d62b9ebce87d8078f0/LICENSE). |

## Training implementations and compact backbones

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [SOFT-VLA](https://github.com/nilay121/Soft-VLA) | Uses images, language and previous pressure commands to control a simulated soft arm while replaying earlier demonstrations during training. | [Paper](https://arxiv.org/abs/2612.28667v1), [MuJoCo simulator](https://github.com/nilay121/Soft-VLA/tree/30d9ed4a128d16cad975fa71738f15108d0d2408/simulator) and [training code](https://github.com/nilay121/Soft-VLA/tree/30d9ed4a128d16cad975fa71738f15108d0d2408/VLA_control). No license or trained checkpoint confirmed. |
| [TinyVLA](https://github.com/liyaxuanliyaxuan/TinyVLA) | Compact LLaVA/Pythia visual-language backbone combined with robot policy heads and action-data training workflows. | Training and Franka evaluation code, HDF5 data conventions and pretrained VLM backbone links; a trained robot-policy checkpoint was not confirmed. [MIT source](https://github.com/liyaxuanliyaxuan/TinyVLA/blob/94f441827b45e4f76316ef6a0ae443736dc93a5d/LICENSE). |

## Model families with noncommercial terms

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [SageVLA-A series / former InternVLA-A](https://github.com/Sage-PhysicalAI/SageVLA-A-series) | Versioned VLA family with robot-specific action normalization, deployment interfaces and earlier latent-foresight variants. | Current SageVLA-A2 checkpoints and deployment tutorials; older InternVLA-A1/A1.5 releases have separate branches. Code and the reviewed base weight card use noncommercial share-alike terms. [CC BY-NC-SA 4.0](https://github.com/Sage-PhysicalAI/SageVLA-A-series/blob/677cb150311868e44aa1cdfeb3ea2d994e468f36/LICENSE). |

## Choosing a resource

1. Choose the exact checkpoint and distinguish a fine-tuning base from a robot/task-specific policy. Keep model, tokenizer and processor revisions together.
2. Match camera order, state units, action representation, normalization, control frequency and action-chunk timing to the robot.
3. Compare task-level results under the same evaluation protocol, adaptation data and inference hardware. Record failed trials and the actual source revision.

## Related directories

[RoboModels](https://github.com/RoboGoGoGo/RoboModels) is the broad model index.
[RoboVLA](https://github.com/RoboGoGoGo/RoboVLA), [RoboWMA](https://github.com/RoboGoGoGo/RoboWMA), [RoboHands](https://github.com/RoboGoGoGo/RoboHands), [RoboSim2Real](https://github.com/RoboGoGoGo/RoboSim2Real), [RoboSensors](https://github.com/RoboGoGoGo/RoboSensors) and [RoboDeploy](https://github.com/RoboGoGoGo/RoboDeploy) provide focused catalogs.
See [RoboData](https://github.com/RoboGoGoGo/RoboData) for datasets, [RoboBench](https://github.com/RoboGoGoGo/RoboBench) for evaluation suites, [RoboSim](https://github.com/RoboGoGoGo/RoboSim) for simulators, [RoboHardware](https://github.com/RoboGoGoGo/RoboHardware) for complete robot platforms, [RoboTeleop](https://github.com/RoboGoGoGo/RoboTeleop) for collection systems and [RoboTools](https://github.com/RoboGoGoGo/RoboTools) for general software.

## Review and licensing

Review dates record inspection of official project documentation and available license notices. Inclusion does not establish that we have installed, reproduced, benchmarked or integrated a project. Publisher-reported results retain their original evaluation conditions. No ranking or universal robot compatibility is implied.

Code, pretrained weights, datasets, hardware designs and dependencies may have different terms. A linked code license does not license every artifact. Publicly readable files with no stated license are not treated as permission to reuse them; contributions should label unresolved terms explicitly.

Original directory text is licensed under [CC BY 4.0](LICENSE). Original validation code is licensed under [Apache 2.0](LICENSE-APACHE). Listed resources retain their own licenses. See [LICENSING.md](LICENSING.md). Attribute RoboGoGoGo and contributors, link the source and license, and identify modifications when reusing directory text.

To contribute, follow [CONTRIBUTING.md](CONTRIBUTING.md). Validate locally with `python3 scripts/check.py` and `git diff --check`.
