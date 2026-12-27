# Installing discord.py

## Check Python

Open a terminal and check your Python version:

```bash
python --version
```

On Windows, the Python launcher is also useful:

```powershell
py --version
```

Use a Python version supported by the discord.py release you install.

## Create a project folder

```powershell
mkdir my-discord-bot
cd my-discord-bot
```

## Create a virtual environment

A virtual environment keeps this project's packages separate from other Python projects.

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

On macOS or Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

## Install the library

```bash
python -m pip install -U discord.py
```

Check that it imports:

```bash
python -c "import discord; print(discord.__version__)"
```

## Optional voice support

For voice features, install the voice extra:

```bash
python -m pip install -U "discord.py[voice]"
```

Voice playback also requires an audio source such as FFmpeg for common file-based workflows. See the [voice guide](../advanced/voice.md).

## Save dependencies

```bash
python -m pip freeze > requirements.txt
```

Later, recreate the environment with:

```bash
python -m pip install -r requirements.txt
```

!!! warning "Do not install packages into a different Python by accident"
    Prefer `python -m pip` after activating the environment. It makes it much clearer which interpreter receives the package.

## Troubleshooting installation

- `No module named discord`: install using the interpreter that runs the script.
- `pip is not recognized`: use `py -m pip` on Windows or `python3 -m pip` on macOS/Linux.
- `discord.py` conflicts with a package named `discord`: remove the unrelated `discord` package and install `discord.py`.
- Voice imports fail: install the voice extra and verify its platform dependencies.

Official guide: [discord.py Introduction](https://discordpy.readthedocs.io/en/stable/intro.html).
