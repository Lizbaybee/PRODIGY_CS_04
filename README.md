# PRODIGY_CS_04
A basic keylogger program that records and logs keystrokes

# Keylogger (Educational)

> **IMPORTANT:** This project is provided **strictly for educational, research, or defensive** purposes (learning how keyloggers work so you can detect and defend against them). **Do not** use this code to capture keystrokes from other people’s devices or systems without *explicit, informed consent*. Unauthorized logging of keystrokes is illegal in many jurisdictions and unethical.

---

## Table of contents

* [Overview]
* [Features]
* [Requirements]
* [Installation]
* [Usage]
* [How it works]
* [Configuration]
* [Safety, ethics & legal]
* [Troubleshooting]

---

## Overview

This is a **simple keyboard event listener** implemented in Python using the `pynput` library. It demonstrates how to capture key presses and write them to a local `log.txt` file in small batches. The project exists to help students and security practitioners understand input-event monitoring and defensive detection patterns.

## Features

* Listens for keyboard presses and releases.
* Collects keystrokes in batches (default: 10 keystrokes) and appends them to `log.txt`.
* Writes a new line for spaces to improve readability.
* Stops listening when the `Esc` key is released.

## Requirements

* Python 3.8+ recommended
* `pynput` Python package

Install the dependency with:

```bash
pip install pynput
```

## Installation

1. Copy the script into a file, e.g. `keylogger.py`.
2. Ensure `pynput` is installed (see Requirements).
3. Run in a controlled environment (your own test machine or an isolated VM).

## Usage

Run the script from a terminal:

```bash
python keylogger.py
```

Behavior:

* The program prints each key press to the console (e.g. `Key.space pressed` or `'a' pressed`).
* Every 10 collected keys it appends them to `log.txt` and clears the in-memory buffer.
* Pressing `Esc` will stop the listener and end the program.

**Do not** run this script on systems you do not own or have explicit permission to test.

## How it works 

* The script creates a `Listener` that triggers two callbacks:

  * `on_press(key)` — called when a key is pressed. It appends the key to a list and increments a counter.
  * `on_release(key)` — called when a key is released. If the released key is `Key.esc`, the listener stops.
* After every N keystrokes (default N = 10), the script calls `write_file(keys)` to append the captured keys to `log.txt`.
* `write_file` converts key objects to strings, filters out most special keys, and writes readable text (space is written as newline for readability).

## Configuration

You can safely adapt the non-malicious parts for experimentation:

* **Batch size**: Change the number `10` in the `if count >= 10:` check to flush different sized batches.
* **Output filename**: Change `"log.txt"` to another local filename for testing.
* **Console-only mode**: Instead of writing to a file, print a sanitized string to console for easy testing and to avoid persistent logs.

**Do not** add persistence mechanisms, remote exfiltration, or background stealth features.

## Safety, Ethics & Legal

* Use only on systems you own or administer, or when you have clear written consent from the owner.
* This code can be misused to invade privacy or commit crimes. The author and maintainers **do not** endorse malicious use.
* If you are exploring keylogger detection/defense, prefer isolated environments (virtual machines, disposable testing systems).
* Familiarize yourself with laws and workplace policies before testing (wiretapping and privacy laws vary by country/state).

## Troubleshooting

* `ModuleNotFoundError: No module named 'pynput'` — install with `pip install pynput`.
* Script not capturing keys in some environments — ensure the script has required permissions. On macOS you may need to grant Accessibility permissions for Python in System Preferences.
* If keys appear as `Key.shift` or other special keys and you want to include them, modify `write_file` to handle additional `Key.*` values.

