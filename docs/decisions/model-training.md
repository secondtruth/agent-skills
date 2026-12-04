# Model training skill

## Decision

Build an original `model-training` skill in the engineering plugin. It covers the two ends of a training that the found skills leave out: what is settled before any data exists (prior art, target, data and licences, test set, base and method, baseline and criteria) and how the result is judged afterwards. The run's mechanics stay with trainer-specific skills, which the skill links as alternatives for that part.

The content comes from two finished trainings (a recurring language-model fine-tune and image LoRAs) and one planning session for a behavioural fine-tune: each step answers a follow-up the user had to give.

## Scouting, 2026-12-04

Discovery terms: fine-tuning, LoRA training, machine-learning training, on the GitHub topics `claude-skills`, `agent-skills` and `claude-code-skills`. Each SKILL.md below was fetched and read.

| Find | Kind | Verdict |
|---|---|---|
| [instax-dutta/finetune-llm](https://github.com/instax-dutta/finetune-llm) (MIT) | single skill, no marketplace | Reference: hardware probe, engine choice, smoke test, neutral evaluator, provenance for language-model fine-tunes. Starts at the run; nothing on prior art, target, licences or checkpoint choice. Its smoke-test criteria (loss falls, memory in plan, weights nonzero) are taken over in our own words. |
| [tarioch/llm-finetune-skills](https://github.com/tarioch/llm-finetune-skills) (MIT) | two skills, no marketplace | Reference: Unsloth LoRA and Ollama packaging. |
| [Rinne414/lora-training-skill](https://github.com/Rinne414/lora-training-skill) (MIT) | three skills, no marketplace | Reference: image LoRA from collection to upload, bound to one toolchain and one image source. |
| [jananthan30/ml-pipeline](https://github.com/jananthan30/ml-pipeline) (Apache-2.0) | single skill | Rejected: sixteen steps, each behind the user's explicit permission, with notebooks as the medium. The opposite of a training that runs from a one-line request. |
| [Umaraslam66/ml-superpowers](https://github.com/Umaraslam66/ml-superpowers) (MIT) | thirteen skills | Not used: training neural networks from scratch (overfit first, tune, regularise), a different job from fine-tuning a released base. |

## Review scenarios

Desk review of the instructions, without independent behavioural runs:

- "Train a LoRA for station idents" starts with the released adapters and the base model with a prompt, then the image sources and their terms.
- "Fine-tune a model on my chat history" asks for the wanted behaviour and its limits before the scope is set, and treats the labelling model as a source.
- A newer base the tooling has never run is first proven with a configuration the tooling ships.
- "Which checkpoint is best?" gets samples from fixed prompts side by side and a recommendation, with the choice left to the user.
- A request to debug a CUDA out-of-memory error falls to the trainer's own documentation.

## Delivery state

Source skill, plugin descriptions and keywords, and the README row are updated; the engineering manifests are bumped in the same pull request. Installed copies remain generated outputs.
