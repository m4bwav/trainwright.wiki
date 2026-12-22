You need **Git** to download ai-toolkit (and most other trainers), which are shared as Git repositories. trainwright itself does not call Git except to record which trainer commit a run used. Any recent version works.

## Do you already have it?

Open a terminal (Windows: press Start, type `PowerShell`, press Enter. macOS: press Cmd+Space, type `Terminal`, press Enter. Linux: Ctrl+Alt+T) and run:

```sh
git --version
```

If it prints `git version` and a number, skip to [Install ai-toolkit](Install-AI-Toolkit). If it prints `'git' is not recognized` or `command not found`, install it below.

## Windows

1. Go to the official download page, <https://git-scm.com/downloads/win>, and click the 64-bit **Git for Windows/x64 Setup**.
2. Run it and keep the default choices on every screen; click **Install**, then **Finish**.
3. Close the terminal and open a new one.

Or with winget:

```sh
winget install --id Git.Git --exact
```

## macOS

Not tested on macOS; written from <https://git-scm.com/downloads/mac>, read 2026-12-06.

Run `git --version` in Terminal. If Git is missing, macOS offers to install the Command Line Developer Tools, which include it; click **Install**. Homebrew users can run `brew install git` instead.

## Linux

Not tested on Linux; written from <https://git-scm.com/downloads/linux>, read 2026-12-06. On Debian and Ubuntu:

```sh
sudo apt update
sudo apt install git
```

## Check the install

```sh
git --version
```

<!-- outputs: skip (each computer prints its own) -->
```text
git version 2.55.0.windows.3
```

That is from Windows 11 on 2026-12-06.

## If something goes wrong

- `'git' is not recognized` right after installing: open a new terminal, or restart the agent, so it sees the new PATH.
- More in [Troubleshooting](Troubleshooting).
