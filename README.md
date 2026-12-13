# Chained‑Echoes‑Cheats

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-db2777?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-d97706?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-65a30d?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-b45309?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-0d9488?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
</div>

**Short pitch**
*Chained‑Echoes‑Cheats* is a lightweight, cross‑platform toolkit that augments the gameplay experience of *Chained Echoes* by providing a suite of well‑documented, user‑friendly commands. Built with a focus on stability and accessibility, the project empowers players to tweak in‑game parameters, automate repetitive actions, and explore hidden mechanics without compromising the integrity of the original game files.

---

## What you get

| Feature | Description |
|---------|-------------|
| **Dynamic Parameter Control** | Adjust core attributes such as health, stamina, and skill cooldowns on the fly. |
| **Automated Quest Assistance** | Trigger quest events, accept or complete objectives, and navigate complex dialogue trees. |
| **State Snapshotting** | Capture and restore full game state, enabling “undo” functionality for experimental playthroughs. |
| **Scriptable API** | Expose a Python‑like scripting interface for advanced users to write custom macros and sequences. |
| **Telemetry & Logging** | Record command usage, errors, and performance metrics for troubleshooting and community sharing. |
| **Cross‑Platform Compatibility** | Works seamlessly on Windows, macOS, and Linux with minimal dependencies. |
| **Open‑Source Licensing** | MIT license encourages community contributions and ensures transparency. |

---

## First run

1. **Clone the repository**
   ```bash
 git clone https://github.com/YourUsername/Chained-Echoes-Cheats.git
 cd Chained-Echoes-Cheats
   ```

2. **Install prerequisites**
 - **Python 3.10+** (required for the CLI wrapper).
 - **pip** (Python package manager).

   ```bash
 python -m pip install -r requirements.txt
   ```

3. **Launch the CLI**
   ```bash
 python src/chained_echoes_cli.py
   ```

 The console will display a brief welcome message and the list of available commands.

4. **Connect to the game**
 - Ensure *Chained Echoes* is running in **debug mode** (or with a dedicated API endpoint).
 - From the CLI, execute `connect` to establish the first session.

5. **Try a sample command**
   ```bash
 set-health 999
   ```

 The game should instantly update the player’s health bar. If you see any errors, consult the **Update Notes** section below.

---

## Command reference table

| Command | Syntax | Parameters | Effect | Example |
|---------|--------|------------|--------|---------|
| `connect` | `connect [--host HOST] [--port PORT]` | *Optional* host and port | Establishes a connection to the running game instance. | `connect --host 127.0.0.1 --port 5000` |
| `set-health` | `set-health VALUE` | Integer | Sets the player’s health to *VALUE*. | `set-health 500` |
| `set-stamina` | `set-stamina VALUE` | Integer | Adjusts stamina. | `set-stamina 200` |
| `toggle-godmode` | `toggle-godmode` | None | Enables or disables invulnerability. | `toggle-godmode` |
| `save-state` | `save-state [NAME]` | Optional name | Creates a snapshot of the current game state. | `save-state "mid_battle"` |
| `load-state` | `load-state NAME` | Name | Restores a previously saved state. | `load-state "mid_battle"` |
| `run-script` | `run-script FILE_PATH` | Path to script file | Executes a batch of commands from a script. | `run-script scripts/auto_quest.py` |
| `list-scripts` | `list-scripts` | None | Lists all available scripts in the `scripts/` directory. | `list-scripts` |
| `help` | `help [COMMAND]` | Optional command | Displays detailed usage information. | `help set-health` |
| `exit` | `exit` | None | Closes the CLI session. | `exit` |

> **Tip:** The CLI supports tab‑completion on supported terminals. Press `<Tab>` after typing a command to auto‑complete options.

---

## Update notes

| Version | Release Date | Highlights |
|---------|--------------|------------|
| **1.0.0** | 2023‑06‑15 | Initial release – core command set, state snapshotting, and script engine. |
| **1.1.0** | 2023‑08‑02 | Added quest automation commands, improved logging, and updated API compatibility. |
| **1.2.0** | 2023‑12‑10 | Introduced cross‑platform packaging, optional GUI launcher, and enhanced error handling. |
| **1.3.0** | 2024‑04‑18 | Performance optimizations, new telemetry metrics, and community‑contributed scripts. |
| **1.4.0** | 2024‑07‑05 | Updated to support the latest game patch v2.3, added dynamic parameter monitoring. |

**Installation of updates**

```bash
git pull origin main
python -m pip install -r requirements.txt
```

> **Important:** Always back up your game data before applying an update. The `save-state` command can be used to create a restore point.

---

## Questions

**How do I create a custom script?**
Scripts are plain text files written in the project's DSL (Domain‑Specific Language). Each line is a command; comments start with `#`. Example:

```txt
# Auto‑quest script
connect
set-health 1000
toggle-godmode
run-script subquests.py
```

Place the file under `scripts/` and run it with `run-script script_name`.

**What if the game rejects my commands?**
Some newer patches introduce stricter API checks. If a command fails, the CLI will print an error message detailing the issue. Consult the **Update notes** to verify compatibility, or file an issue on GitHub with the exact error trace.

**Is there a graphical interface?**
Yes – the optional `gui/` folder contains a minimal Qt‑based launcher that exposes the same command set via a user‑friendly window. Install the Qt dependencies and run:

```bash
python gui/launcher.py
```

**Can I contribute?**
Absolutely! Fork the repository, create a feature branch, and submit a pull request. Before starting, read the `CONTRIBUTING.md` guide for coding standards and testing procedures.

**Where can I report bugs?**
Open an issue in the GitHub repository. Include your OS, Python version, and a minimal reproducible example. The development team will triage and respond promptly.

---

*Chained‑Echoes‑Cheats* is designed to enhance exploration and creativity while maintaining a respectful relationship with the original game developers. Enjoy the journey, and feel free to share your discoveries with the community!*