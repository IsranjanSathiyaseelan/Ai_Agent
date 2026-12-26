# Ai_Agent

![Python 3.9+](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=flat-square&logo=python&logoColor=white) ![Groq](https://img.shields.io/badge/Groq-F55036?style=flat-square) ![uv](https://img.shields.io/badge/uv-DE5FE9?style=flat-square&logo=uv&logoColor=white)

Ai_Agent is a Python command-line coding agent powered by Groq. It can answer a prompt directly, or call local tools to inspect and modify files inside a sandboxed directory.

[Features](#features) · [Structure](#project-structure) · [Setup](#setup) · [Usage](#running-the-agent) · [Tools](#available-tools) · [Notes](#notes)

---

## Features

- Loads `GROQ_API_KEY` from your environment variables or a `.env` file.
- Sends your prompt to a Groq chat model.
- Gives the model four local tools:
  - list files and directories
  - read file contents
  - write or update files
  - run Python files, with optional arguments
- Restricts every file operation to the `calculator/` directory.

## Project Structure

| Path | Purpose |
| --- | --- |
| `main.py` | Agent entry point. Handles the Groq chat and tool-call flow. |
| `call_function.py` | Validates tool calls and dispatches them to the right function. |
| `config.py` | Shared constants such as `MAX_CHARS`. |
| `functions/` | Tool implementations and their schemas. |
| `calculator/` | Sandboxed workspace containing a sample calculator app. |
| `test.py` | Helper script for quick local testing. |

## Requirements

- Python 3.9 or newer
- A Groq API key
- `uv` (recommended) or `pip`

---

## Setup

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd Ai_CodeAgent
```

### 2. Create and activate a virtual environment

Windows (PowerShell):

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

macOS / Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

With `uv`:

```bash
uv sync
```

With `pip`:

```bash
pip install -e .
```

### 4. Set your API key

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_api_key_here
```

---

## Running the Agent

Run these commands from the project root.

Basic usage:

```bash
python main.py "List files in the calculator folder"
```

Or with `uv`:

```bash
uv run python main.py "List files in the calculator folder"
```

Add `--verbose` to print token usage:

```bash
python main.py --verbose "Read pkg/calculator.py"
```

```bash
uv run python main.py --verbose "Read pkg/calculator.py"
```

> [!NOTE]
> **Windows note:** `uv run main.py ...` may fail in some environments. Use `uv run python main.py ...` instead.

## Available Tools

All tools are limited to the `calculator/` directory.

| Tool | Description |
| --- | --- |
| `get_files_info(directory)` | Lists files and directories inside the sandbox. |
| `get_file_content(file_path)` | Reads a file, up to `MAX_CHARS` characters. |
| `write_file(file_path, content)` | Creates or overwrites a file in the sandbox. |
| `run_python_file(file_path, args)` | Runs a Python file in the sandbox with optional arguments. |

## Running the Sample Calculator

```bash
python calculator/main.py "3 + 5"
```

## Notes

- Model: `llama-3.3-70b-versatile`.
- Tool calling uses the Groq chat `tools` / `tool_choice` format.
- File reads are capped by `MAX_CHARS` in `config.py`.
