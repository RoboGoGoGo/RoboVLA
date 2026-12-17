# Awesome Vision-Language-Action Models

**Website directory:** [Browse on RoboGoGoGo](https://robogogogo.com/resource/robovla/).

A curated guide to vision-language-action (VLA) models for robotics: language-conditioned action prediction, released checkpoints, fine-tuning methods and inference interfaces.

**8 curated projects and resources.** Initial source review: **2026-12-17**.

The focus is the connection from images and instructions to robot actions. General vision-language models without an action interface belong elsewhere. World-model planning and joint future/action prediction are covered in RoboWMA; overlapping methods may be cross-linked. Released weights, training code and evaluation recipes are distinct artifacts.

**Contributions welcome:** [Suggest a resource or correction](CONTRIBUTING.md), open an issue, or submit a pull request. Small fixes are useful contributions.

## Contents

- [Model families and released policies](#model-families-and-released-policies)
- [Adaptation and language-conditioned implementations](#adaptation-and-language-conditioned-implementations)
- [Choosing a resource](#choosing-a-resource)
- [Related directories](#related-directories)
- [Review and licensing](#review-and-licensing)

## Model families and released policies

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [Isaac GR00T](https://github.com/NVIDIA/Isaac-GR00T) | Humanoid-oriented action models with embodiment interfaces and fine-tuning workflows. | Code and publisher checkpoint links; model weights use separate NVIDIA terms and dependencies can require gated access. [Apache-2.0 code](https://github.com/NVIDIA/Isaac-GR00T/blob/main/LICENSE). |
| [MolmoAct2](https://github.com/allenai/molmoact2) | Action-reasoning models joining visual-language representations to a continuous action expert. | Base and robot/benchmark-specific checkpoint links; select the matching embodiment and inspect each model card. [Apache-2.0 code](https://github.com/allenai/molmoact2/blob/main/LICENSE). |
| [openpi](https://github.com/Physical-Intelligence/openpi) | Training, adaptation and inference for the Physical Intelligence pi model family. | Base checkpoints and example policies; camera/state/action bindings and checkpoint-specific terms remain part of deployment. [Apache-2.0 code](https://github.com/Physical-Intelligence/openpi/blob/main/LICENSE). |
| [OpenVLA](https://github.com/openvla/openvla) | Open vision-language-action model with pretraining, fine-tuning and inference examples. | Released checkpoints; underlying Llama/base-model terms can apply independently of the source license. [MIT code](https://github.com/openvla/openvla/blob/main/LICENSE). |
| [RDT](https://github.com/thu-ml/RoboticsDiffusionTransformer) | Language-conditioned diffusion-transformer robot policies using multi-view observations and action chunks. | Pretrained checkpoints and fine-tuning code; review backbone terms and target-robot action adapters. [MIT code](https://github.com/thu-ml/RoboticsDiffusionTransformer/blob/main/LICENSE). |
| [SmolVLA through LeRobot](https://github.com/huggingface/lerobot) | Compact vision-language-action policy and training/inference integration in the LeRobot framework. | See the [SmolVLA model card](https://huggingface.co/lerobot/smolvla_base); other LeRobot policies are not all VLAs. [Apache-2.0 code](https://github.com/huggingface/lerobot/blob/main/LICENSE). |

## Adaptation and language-conditioned implementations

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [OpenVLA-OFT](https://github.com/moojink/openvla-oft) | OpenVLA adaptation and action-chunk inference implementation with benchmark evaluation examples. | Fine-tuned checkpoint links; inherited OpenVLA/base-model licenses and normalization requirements still apply. [MIT code](https://github.com/moojink/openvla-oft/blob/main/LICENSE). |
| [RoboFlamingo](https://github.com/RoboFlamingo/RoboFlamingo) | Fine-tunes pretrained vision-language backbones for language-conditioned robot manipulation. | Publisher checkpoint links; vision/language backbones and CALVIN evaluation dependencies have separate requirements. [MIT code](https://github.com/RoboFlamingo/RoboFlamingo/blob/main/LICENSE). |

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
