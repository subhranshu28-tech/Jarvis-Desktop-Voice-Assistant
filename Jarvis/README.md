# Jarvis module

This directory contains the runnable assistant script. For setup, requirements, database initialization, and limitations, see the [repository README](../README.md).

## Files

| File | Purpose |
| --- | --- |
| `jarvis.py` | The assistant: text-to-speech, speech recognition, and command matching |
| `data.txt` | Scratch data used by the original project |

## Run

From this directory:

```bash
python jarvis.py
```

## Supported commands

`time`, `date`, `wikipedia <topic>`, `play music <song>`, `open youtube`, `open google`, `change your name`, `screenshot`, `tell me a joke`, `shutdown`, `restart`, `offline` / `exit`.

## Notes

- Windows-oriented: the screenshot path and shutdown/restart commands assume Windows.
- Speech recognition and Wikipedia need an internet connection.
- The assistant listens continuously; there is no wake word in this variant.
- `pyaudio` is required by `SpeechRecognition` but is not listed in `requirements.txt` — install it separately.
