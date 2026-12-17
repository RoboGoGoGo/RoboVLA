# Awesome Vision-Language-Action Models

**Website directory:** [Browse on RoboGoGoGo](https://robogogogo.com/resource/robovla/).

A curated guide to vision-language-action (VLA) models for robotics: language-conditioned action prediction, released checkpoints, fine-tuning methods and inference interfaces.

**14 curated projects and resources.** Source review: **2026-12-17**. Read the [project reviews and findings](reviews/2026-12-17.md), with [exact source revisions](reviews/sources.json). See the [research expansion](reviews/2026-12-17-round-2.md) for additional project reviews.

The focus is the connection from images and instructions to robot actions. General vision-language models without an action interface belong elsewhere. World-model planning and joint future/action prediction are covered in RoboWMA; overlapping methods may be cross-linked. Released weights, training code and evaluation recipes are distinct artifacts.

**Contributions welcome:** [Suggest a resource or correction](CONTRIBUTING.md), open an issue, or submit a pull request. Small fixes are useful contributions.

## Contents

- [Model families and released policies](#model-families-and-released-policies)
- [Adaptation and language-conditioned implementations](#adaptation-and-language-conditioned-implementations)
- [Related generalist language-conditioned policies](#related-generalist-language-conditioned-policies)
- [Choosing a resource](#choosing-a-resource)
- [Related directories](#related-directories)
- [Review and licensing](#review-and-licensing)

## Model families and released policies

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [CogACT](https://github.com/microsoft/CogACT) | Componentized VLA with a vision-language cognition backbone and diffusion action module. | Code, checkpoint links, SimplerEnv evaluation and a server/client deployment example; retain source-dataset action normalization. [MIT code](https://github.com/microsoft/CogACT/blob/b174a1b86deedfab4d198d935207e7bb0527994e/LICENSE). |
| [InternVLA-M1](https://github.com/InternRobotics/InternVLA-M1) | Spatially guided training framework with separate language and action heads. | MIT code; the reviewed [main checkpoint card](https://huggingface.co/InternRobotics/InternVLA-M1) declares CC BY-NC-SA 4.0 weights. Inspect task-specific checkpoint terms. [MIT code](https://github.com/InternRobotics/InternVLA-M1/blob/7f42cf279a3b15d79507b632d37921f5f2f073ba/LICENSE). |
| [Isaac GR00T](https://github.com/NVIDIA/Isaac-GR00T) | Humanoid-oriented action models with embodiment interfaces and fine-tuning workflows. | Code and publisher checkpoint links; model weights use separate NVIDIA terms and dependencies can require gated access. [Apache-2.0 code](https://github.com/NVIDIA/Isaac-GR00T/blob/83485ee431d67abd90f3d7032e917df368bef05f/LICENSE). |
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
| [OpenVLA-OFT](https://github.com/moojink/openvla-oft) | OpenVLA adaptation and action-chunk inference implementation with benchmark evaluation examples. | Fine-tuned checkpoint links; inherited OpenVLA/base-model licenses and normalization requirements still apply. [MIT code](https://github.com/moojink/openvla-oft/blob/e4287e94541f459edc4feabc4e181f537cd569a8/LICENSE). |
| [RoboFlamingo](https://github.com/RoboFlamingo/RoboFlamingo) | Fine-tunes pretrained vision-language backbones for language-conditioned robot manipulation. | Publisher checkpoint links; vision/language backbones and CALVIN evaluation dependencies have separate requirements. [MIT code](https://github.com/RoboFlamingo/RoboFlamingo/blob/1475a07d043a62bb07ab11abfc71115bb72e2a16/LICENSE). |

## Related generalist language-conditioned policies

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [Octo](https://github.com/octo-models/octo) | Generalist transformer robot policy with language or goal-image conditioning and diffusion action heads. | Pretrained base/small checkpoints, fine-tuning and inference notebooks; match observation tokens, action heads, task conditioning and normalization. [MIT source](https://github.com/octo-models/octo/blob/241fb3514b7c40957a86d869fecb7c7fc353f540/LICENSE). |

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
