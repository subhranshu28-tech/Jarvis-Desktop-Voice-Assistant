# Jarvis Desktop Voice Assistant

**A Python desktop voice assistant that handles everyday Windows tasks — time, Wikipedia, music, screenshots, jokes, and system shutdown — using speech recognition and text-to-speech.**

![Python](https://img.shields.io/badge/python-3.8%2B-3776AB?logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/platform-Windows-0078D4?logo=windows&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-2ea44f)

> This repository is a fork of [kishanrajput23/Jarvis-Desktop-Voice-Assistant](https://github.com/kishanrajput23/Jarvis-Desktop-Voice-Assistant), originally by **Kishan Kumar Rai** and released under the MIT License. The instructions below match the script in this fork.

Jarvis listens to a spoken command, matches a handful of intents, and responds out loud. It is intentionally small: one Python script, a short requirements list, and no external services beyond Google's speech recognizer and Wikipedia.

## Features

- Greets you based on the time of day
- Tells the current **time** and **date**
- Summarizes a topic from **Wikipedia**
- Plays a random matching song from `~/Music` (`C:\Users\<you>\Music`)
- Opens **YouTube** or **Google** in the browser
- Takes a **screenshot** and saves it to `~/Pictures/screenshot.png`
- Tells a random **programming joke** via `pyjokes`
- Lets you **rename** the assistant; the name persists in `assistant_name.txt`
- **Shuts down** or **restarts** the PC on command
- Exits cleanly when you say “offline” or “exit”

## Requirements

- **Python 3.8+**
- A working **microphone**
- An internet connection for Google speech recognition and Wikipedia
- **Windows** for the screenshot path and `shutdown` commands (the rest is largely cross-platform)

## Installation

```bash
git clone https://github.com/subhranshu28-tech/Jarvis-Desktop-Voice-Assistant.git
cd Jarvis-Desktop-Voice-Assistant

python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
pip install pyaudio
```

`SpeechRecognition` uses PyAudio to read the microphone. If `pip install pyaudio` fails, install the matching wheel for your Python version or use your platform's package manager (for example `sudo apt install python3-pyaudio` on Debian/Ubuntu).

## Run

The script lives in the `Jarvis/` directory and uses relative paths, so run it from there:

```bash
cd Jarvis
python jarvis.py
```

Jarvis greets you and starts listening. Speak one of the commands below.

## Commands

| Say | Result |
| --- | --- |
| `time` | Reads the current time |
| `date` | Reads the current date |
| `wikipedia <topic>` | Speaks a two-sentence summary |
| `play music <song>` | Plays a matching file from `~/Music` |
| `open youtube` | Opens YouTube |
| `open google` | Opens Google |
| `change your name` | Prompts for a new assistant name |
| `screenshot` | Saves a screenshot to `~/Pictures/screenshot.png` |
| `tell me a joke` | Tells a programming joke |
| `shutdown` | Shuts down the machine |
| `restart` | Restarts the machine |
| `offline` / `exit` | Stops the assistant |

Matching is substring-based, so keep commands short and close to the phrases above.

## Project layout

```
Jarvis-Desktop-Voice-Assistant/
├── Jarvis/
│   ├── jarvis.py          # The entire assistant
│   ├── data.txt           # Scratch data
│   └── README.md
├── Images/                # Screenshots used by the original README
├── Presentation/          # Original project presentation
├── requirements.txt
├── LICENSE                # MIT, Kishan Kumar Rai
└── README.md
```

## Notes and limitations

- **No wake word.** The assistant listens continuously after launch; there is no “Hey Jarvis” trigger.
- **Internet required** for speech-to-text and Wikipedia; offline commands will not work.
- **Windows-oriented.** `screenshot()` writes to `~\Pictures`, `play_music()` uses `os.startfile` on `~\Music`, and shutdown/restart call Windows `shutdown` flags.
- **Music matching is filename-based** in `~/Music`; there is no streaming integration.
- **No automated tests.** It is a learning project, not a packaged assistant.
- **Microphone permissions** must be granted to the terminal or Python process.

## Credits and license

Original project by **Kishan Kumar Rai** ([@kishanrajput23](https://github.com/kishanrajput23)). This fork keeps the original [MIT License](LICENSE).
