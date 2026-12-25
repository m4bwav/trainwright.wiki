## Why does my new LoRA look like the old one?

The trainer went on with the old run. ai-toolkit and VoxCPM continue a run whose output folder already exists. `check` refuses a folder that holds files; train again with `tw.py rerun <recipe> <new-name>`. To go on from a LoRA on purpose, start a new name from it (`network.pretrained_lora_path` in [`config.extra`](Recipe-Format#settings-a-recipe-may-add)).

## Is my rerun the same run?

Ask `tw.py diff <a> <b> --weights` after both have run. Two real runs of 200 steps from one recipe came out at a cosine of 0.9997; when the seed never reached the trainer, at 0.11. Try it once per trainer with two short runs ([Comparing runs](Comparing-Runs#diff)).

## May I sell a LoRA trained on this base?

Set `use` to `sellable` and run `check`. It knows the terms of the common bases and stops at a licence it does not know ([Gates](Gates#licences)). It is a reminder, not legal advice: read the licence file before you sell.

## Why save every 100 steps when I only want the final one?

Style and subject LoRAs often peak in the first few hundred steps and then overcook. One case from the skill's notes: 90 pictures, rank 32, lr 1e-4, best at step 250 and collapsed by 500. Keep every checkpoint and pick by rendering the same test prompts with each.

## Can I train on a person's face or voice?

With a consent record. Set `dataset.subject` and `dataset.consent` ([Gates](Gates#consent)). For someone who has died, the estate or next of kin gives the consent and the run can go ahead for personal use.

## Where do datasets and weights go?

Never in a repository. They stay on your disk, and `tw.py leak` fails on media and weights in tracked files ([Commands](Commands#leak)).

## Does it pick a GPU for me?

No. `check` warns when the local GPU is busy. In the skill, choosing a computer is a separate step (the labwright plugin), and runs longer than an hour need the owner's go-ahead.

## Which trainers are tested?

ai-toolkit is the one `config` writes a real file for, and the one with a measured rerun. Short test runs passed for a video LoRA with musubi-tuner (Wan 2.1 1.3B), a voice LoRA with VoxCPM2 and an LLM with Unsloth. No image LoRA has been trained with musubi-tuner or kohya here, and TRL has not been tried. For everything but ai-toolkit, `config` lists the settings, you write the command, and `run <recipe> -- <command>` puts it behind the same gates.

## Can it make my LoRA smaller?

Yes, `tw.py shrink` ([Comparing runs](Comparing-Runs#shrink)).

## Can I use two LoRAs at once?

Loading both adds them up, and one can spoil the other. For text models `tw.py merge` writes one file in which both keep most of their effect ([Merging LoRAs](Merging-LoRAs)).
