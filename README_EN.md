# BeeDoo

[Version française](README.md)

BeeDoo is an assistive robot based on a [Reachy Mini](https://github.com/pollen-robotics/reachy_mini) (Pollen Robotics). It speaks French like a seven-year-old child, recognizes faces and greets people by first name, chats, offers mini-applications (Toto joke, weather, time and date…), and, with the person's consent, remembers what they tell it.

> **Project status: under construction.** The robot recognizes and greets people, chats, tracks faces, has mini-applications, optional memory and a web interface. More mini-applications and tuning remain to be done.

## Overview

The web interface can be viewed without a robot or key:

```bash
python scripts/demo_interface.py
```

Then open `http://127.0.0.1:8799`. Screenshots can be regenerated with `scripts/faire_captures.sh` (Google Chrome required).

## Requirements

- A Reachy Mini (Lite, USB-connected or Wireless), or the SDK simulation mode.
- Python 3.12 and git.
- An OpenAI API key for conversation, speech recognition and speech synthesis.

## Installation

```bash
git clone --recurse-submodules https://github.com/ticoraph/BeeDoo.git
cd BeeDoo
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pre-commit install
cp .env.example .env
```

If the repository was cloned without `--recurse-submodules`, run `git submodule update --init`. Verify the setup with `pytest`.

Face recognition runs locally with DeepFace. Do not install `opencv-python` alongside the headless package. DeepFace downloads its models from GitHub on first use (about 100 MB).

### Install on another Mac

```bash
brew install python@3.12 git
git clone --recurse-submodules https://github.com/ticoraph/BeeDoo.git
cd BeeDoo
scripts/install.sh
```

The script creates the virtual environment, installs dependencies, creates `.env` and runs tests. Add `OPENAI_API_KEY`, connect the robot and launch `scripts/lancer.command`. macOS may ask for camera and microphone access. Faces and memories live in the unversioned `data/` directory; add people again on a new Mac or copy that directory manually between your own machines.

## Try the robot

Start the robot daemon in one terminal (`reachy-mini-daemon --sim` for simulation):

```bash
source .venv/bin/activate
reachy-mini-daemon
```

In another terminal:

```bash
source .venv/bin/activate
python examples/test_connection.py
```

Do not run two daemons at once. The SDK and daemon must have the same version. The web interface is available at `http://127.0.0.1:8765` while BeeDoo is running.

### Without a robot: simulation

```bash
source .venv/bin/activate
pip install -e ".[sim]"
mjpython -m reachy_mini.daemon.app.main --sim    # macOS
reachy-mini-daemon --sim                         # Linux and Windows
```

In simulation, the computer's microphone and speakers are used instead of the robot's audio board.

## Web interface

The interface has four tabs: **Status** (recognition, last exchanges and mute), **Settings** (volume, voice, face tracking, city and mini-applications), **People** (consented registration, names and memories) and **Log** (recent events without conversation text or personal paths).

By default it listens only on `127.0.0.1`. To access it from another trusted device, set `BEEDOO_WEB_HOST=0.0.0.0` and a long `BEEDOO_WEB_PASSWORD` in `.env`; the connection is plain HTTP and must never be exposed to the Internet.

## Privacy

People data is stored locally in `data/`, which is never versioned. API keys stay in `.env`. Face recognition runs locally and camera images are not stored or sent; only numerical embeddings are kept. Conversation text and audio, greetings and optional memory processing are sent to OpenAI as described in the French documentation. Inform the people concerned and respect their choices.

For contributions, read [`CONTRIBUTING.md`](CONTRIBUTING.md). For vulnerabilities or data leaks, use [`SECURITY.md`](SECURITY.md). Never commit keys, photos, recordings, real conversations, real names or personal paths.

## Repository layout

| Folder | Contents |
|---|---|
| `prompts/` | BeeDoo's personality prompt |
| `src/beedoo/` | Application code (motion, vision, voice, LLM, memory, mini-apps and UI) |
| `tests/` | Tests |
| `scripts/` | Photo, audio, demo UI and screenshot tools |
| `captures/` | Demo-interface screenshots using fictional people |
| `examples/` | Robot connection examples |
| `reachy_mini/` | Official SDK git submodule (read-only) |

## License

Copyright 2026 BeeDoo contributors.

BeeDoo is distributed under the [Apache 2.0](LICENSE) license. The `reachy_mini` submodule has its own license, also Apache 2.0.
