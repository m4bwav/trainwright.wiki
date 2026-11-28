## Why does my new LoRA look like the old one?

The trainer resumed it. ai-toolkit and most trainers continue a run whose output folder already exists. `check` refuses a non-empty `output.dir`; retrain with `tw.py rerun <recipe> <new-name>`. To extend a LoRA on purpose, start a new name from it (`pretrained_lora_path` in ai-toolkit).

## Why save every 100 steps when I only want the final one?

Style and subject LoRAs often peak in the first few hundred steps and then overcook. The skill's reference case: 90 images, rank 32, lr 1e-4, best at step 250 and collapsed by 500. Keep every checkpoint and pick by rendering the held-out sheet at each.

## Can I train on a person's face or voice?

With a consent record. Set `dataset.subject` and `dataset.consent` (`self` or `granted:YYYY-MM-DD <who>`, among others; see [Recipe format](Recipe-Format#consent-values)). For someone who has died, the estate or next of kin records consent and the run can go ahead for personal use.

## Where do datasets and weights go?

Never in a repository. They stay on your disk, and `tw.py leak` fails on media and weights files in tracked files ([Commands](Commands#leak)).

## Does it pick a GPU host for me?

No. `check` warns when the local GPU is busy. In the skill, choosing a host is a separate step (the labwright plugin), and runs longer than an hour need the owner's go-ahead.

## Which trainers are tested?

In 0.1.0 only the ai-toolkit config is marked as proven on a real trainer. The others get a neutral settings file to map by hand, followed by a dry run of a few steps.
