**Ollama is optional.** trainwright uses it at the very end of an LLM fine-tune, to load the GGUF file with `ollama create` and try it with `ollama run`. Image, video and voice training never touch it. The GGUF step itself also needs llama.cpp, described in the skill's [ship reference](https://github.com/m4bwav/trainwright/blob/main/skills/trainwright/references/ship.md) and not yet run end to end. Merge a LoRA into its base before that: since 0.34.1 Ollama takes no adapters. Merge a LoRA into its base before that: since 0.34.1 Ollama takes no adapters.

## Do you already have it?

Open a terminal (Windows: press Start, type `PowerShell`, press Enter. macOS: press Cmd+Space, type `Terminal`, press Enter. Linux: Ctrl+Alt+T) and run:

```sh
ollama --version
```

If it prints `ollama version is` and a number, you are done. If it prints `'ollama' is not recognized` or `command not found`, install it below.

## Windows

1. Go to the official download page, <https://ollama.com/download/windows>, and click **Download for Windows**.
2. Run `OllamaSetup.exe` and click **Install**. Ollama starts in the system tray when it finishes.
3. Close the terminal and open a new one.

Or with winget:

```sh
winget install --id Ollama.Ollama --exact
```

## macOS

Not tested on macOS; written from <https://ollama.com/download/mac>, read 2026-12-06.

1. Download the app from that page, open the `.zip`, and drag **Ollama** into Applications.
2. Open it once; it adds the `ollama` command.

## Linux

Not tested on Linux. The official guide at <https://docs.ollama.com/linux>, read 2026-12-06, offers a manual install from a release archive; follow its "Manual install" steps.

## Check the install

```sh
ollama --version
```

<!-- outputs: skip (each computer prints its own) -->
```text
ollama version is 0.40.19
```

That is from Windows 11 on 2026-12-06.

## If something goes wrong

- `ollama create` fails with `connection refused`: Ollama is not running. Start the Ollama app, or run `ollama serve` in its own terminal.
- On Windows, use `127.0.0.1` rather than `localhost` in any Ollama URL.
- More in [Troubleshooting](Troubleshooting).
