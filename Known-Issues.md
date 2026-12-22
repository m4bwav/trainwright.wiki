## Runs made before 0.6.0 had no fixed seed

Up to 0.5.1, `config` wrote the seed under a key that ai-toolkit does not read. Two runs of one recipe were two different runs. See [Versions and upgrading](Versions-and-Upgrading#to-060).

## No finished LLM fine-tune yet

The way from a fine-tune to Ollama (merge, convert to GGUF, quantize, `ollama create`) was checked against the source of llama.cpp and Ollama, but no model has gone all the way here.

## compare prints 0.0 for a very small p

`p` is rounded to six digits. `0.0` means "smaller than 0.0000005", not zero.

## A gate does not read a licence

It knows the terms of common bases as they were on 2026-12-22 and compares names. A base under another name, or a licence that changed since, needs your own eyes.
