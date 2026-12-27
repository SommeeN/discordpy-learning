# Discord.py Learning

A beginner-friendly, W3Schools-inspired learning site for **discord.py 2.7.x**. It teaches the library with short lessons, complete runnable examples, practical projects, troubleshooting notes, and links to the authoritative API reference.

> This is an independent learning resource. It is not affiliated with, endorsed by, or a replacement for the official discord.py project or Discord.

## Documentation

- **Read the Docs:** import this GitHub repository at [readthedocs.org](https://readthedocs.org/) after creating the project.
- **Official discord.py docs:** <https://discordpy.readthedocs.io/en/stable/>
- **Official API reference:** <https://discordpy.readthedocs.io/en/stable/api.html>

## Build locally

Python 3.10+ is recommended for building the site. The examples target discord.py 2.7.x; consult the official release notes for the currently supported Python versions.

```bash
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate
python -m pip install -r docs/requirements.txt
mkdocs serve
```

Open the local address printed by MkDocs (usually <http://127.0.0.1:8000/>). To create a static build:

```bash
mkdocs build --strict
```

The generated website is placed in `site/`.

## Read the Docs setup

1. Create the new repository `SommeeN/discordpy-learning` and push this project to its default branch.
2. Sign in to [Read the Docs](https://readthedocs.org/), choose **Import a Project**, and connect the new repository.
3. Read the root `.readthedocs.yaml` configuration. Read the Docs detects it and uses MkDocs Material to build the site.
4. Trigger the first build. Later Git pushes will trigger builds when the repository integration is enabled.

## Contents

The `docs/` directory contains the tutorial. `mkdocs.yml` controls the navigation, theme, and search. `.readthedocs.yaml` configures the hosted build.

## Accuracy and scope

This guide is written against the discord.py 2.7.x API and uses original explanations and examples. Discord and discord.py evolve; check the official documentation before relying on a newly introduced or deprecated method. The full generated API reference is intentionally linked to the upstream project rather than copied here, so method signatures and exhaustive class members stay authoritative and current.

## License

The original material in this repository is available under the MIT License. The discord.py project, Discord names, and linked upstream documentation remain under their respective owners' terms.
