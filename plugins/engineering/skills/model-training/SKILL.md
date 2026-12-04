---
name: model-training
license: MIT
description: Train or fine-tune an AI model, LoRA or adapter so that the result is earned and judged — what already exists, the target, data and licences, a frozen test set, base and method, baseline, trial run, checkpoints, evaluation. Use when a model is to be trained, fine-tuned or retrained, or when a training is being planned.
---

# Model training

The run is the cheap part. What a training is worth is settled before the first
step — by the target, the data and the test set — and shown after the last, by a
comparison the trained model had a fair chance to lose. This skill covers those
two ends and the gates between them. The mechanics of a particular trainer belong
to its own documentation, or to a skill for that trainer when one is among your
available skills.

## Before any data

**1. Look for what already does the job.** Three alternatives, each answered in
a sentence: a released model or adapter; a prompt on the untouched base model;
an open pipeline to fork. Of a pipeline, say what is used as it is, what is
adapted and what is written new. Read its licences once for the code and once
for the data: a permissive code licence often sits beside training data under
restricted terms. The untrained alternative stays in the project as the system
to beat. Completion: each alternative has its sentence, and the reason to train
is stated against the best of them.

**2. Write the target.** What the model should do and what it must leave alone,
with the borderline cases and the side each one falls on. Ask the user for the
wanted behaviour and its limits here: a wish that arrives after the scope is set
adds a layer to everything downstream. Cut the target to what the data can
carry; a few hundred examples spread over a dozen areas validate none of them.
Completion: a reader can sort a new example as wanted, unwanted or borderline
from the text alone.

**3. Inventory the data.** Every source with its origin, size, licence and what
its terms allow, for training and for using the result. A model that generates
or labels data is a source like any other: its provider's terms decide whether
its output may train another model. Captions and labels are written in one
style and one language, English unless the base model learned from captions in
another; text the model is to write stays in the languages it will write, as
originals in each.
Files are named uniformly. When the set is thin, either more material is found
or the target is cut, and the choice is stated.

**4. Freeze the test set first.** It is written before the training data
exists and split by scenario: variants, paraphrases and translations of a test
item count as that item and stay out of training. Beside the items for the
target it holds a regression set, things the base does well today.

## Before the long run

**5. Choose base, method and form of release.** Look the current releases up;
model families move faster than memory. The candidate is the newest base that
fits the hardware and that the tooling carries, named with the alternatives and
their sizes, the cost of porting the tooling to it, and the supported model to
fall back on. Training method and form of release — adapter or full model,
shipped merged or separate — each get their reason. Propose names for model and
dataset.

**6. Baseline, then criteria.** Run the test set on the base, on the untrained
alternative and on the previous version when there is one. Then fix the pass
criteria and what may get worse by how much, before the first training run. If
the prompt alone matches the trained model later, the training has yet to earn
its cost. For a behavioural target, confirm that the evaluation separates a
deliberately bad model from the base, and give each metric its counterweight —
a refusal rate beside an over-refusal rate.

**7. Trial run.** A short run with the real configuration passes when the loss
falls from the start, memory stays within the plan, the weights have changed,
and the measured speed gives a forecast for the long run. A base that is new to
the tooling runs first with a configuration the tooling ships, so that one run
measures one thing. Completion: the forecast is stated, and the long run is
started or queued on it.

## The run and after

**8. Run with checkpoints.** Checkpoints and samples are saved at intervals,
the samples from fixed prompts and seeds so that they compare across
checkpoints and versions. One heavy job per GPU; where the host has a job
queue, the run goes through it.

**9. Judge.** Read or look at the samples yourself. Held-out numbers are
compared with the baseline and the previous version; training loss is evidence
of training, the held-out comparison is evidence of quality. Lay the
checkpoints side by side for the user, whose choice it is, and list the ways to
improve.

**10. Record and repeat.** Beside the weights: a data manifest with counts and
hashes, the configuration, the base model's revision, package versions, the
measured numbers, time and memory. A training meant to recur gets one script
that rebuilds the data, trains and evaluates. Enter the result where the
project lists its models.

## What this skill leaves to others

- Engine choice, memory budgets and the silent failures of a language-model
  fine-tune (a run that finishes in seconds, an adapter of zeros):
  [finetune-llm](https://github.com/instax-dutta/finetune-llm).
- An Unsloth LoRA and its packaging for Ollama:
  [llm-finetune-skills](https://github.com/tarioch/llm-finetune-skills).
- Collecting, tagging and curating images for a character or style LoRA:
  [lora-training-skill](https://github.com/Rinne414/lora-training-skill).

Each covers the run for one toolchain and starts where steps 1 to 6 end.
