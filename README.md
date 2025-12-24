# ctxpack 📦

[![PyPI version](https://badge.fury.io/py/ctxpack.svg)](https://pypi.org/project/ctxpack/)
![License](https://img.shields.io/pypi/l/ctxpack)
![Python Version](https://img.shields.io/pypi/pyversions/ctxpack)

**Automatically gather project context and generate Markdown prompt packages for LLMs.**

Stop manually copy-pasting files into ChatGPT. `ctxpack` intelligently selects the most relevant files from your project and packages them into a single Markdown document ready for any LLM.

- 🔗 **View on PyPI:** [https://pypi.org/project/ctxpack/](https://pypi.org/project/ctxpack/)
- 📦 **Zero-Config MVP:** Works out of the box with sensible defaults.
- 🧠 **Smart Selection:** Uses import graph analysis to find relevant code dependencies.

## Installation

```bash
pip install ctxpack
```

Or with `pipx` (recommended for CLI usage):

```bash
pipx install ctxpack
```

## Quick Start

```bash
# Initialize ctxpack in your project
cd my-project
ctxpack init

# Generate a context package (autocopies to clipboard if you pipe it)
ctxpack pack | pbcopy

# Generate with smart mode (import/reference analysis)
ctxpack pack --mode smart

# Watch for changes and auto-regenerate
ctxpack watch --out context.md
```

## How It Works

1.  **Scans** your project, respecting `.gitignore` and `.ctxpackignore`.
2.  **Ranks** files based on:
    *   **Recency:** Recently edited files score higher.
    *   **Size:** Smaller configuration-like files score higher.
    *   **References (Smart Mode):** Files that are heavily imported or imported by your active files get a boost.
3.  **Packages** the top N files into a single Markdown artifact.

## Commands

### `ctxpack init`

Creates a `.ctxpack/` configuration folder and `.ctxpackignore` file with sensible defaults.

```bash
ctxpack init          # Initialize in current directory
ctxpack init --force  # Overwrite existing configuration
```

### `ctxpack pack [PATH]`

Scans your project, ranks files by relevance, and outputs a Markdown context package.

```bash
ctxpack pack                           # Pack current directory
ctxpack pack ./src                     # Pack specific path
ctxpack pack --max-files 10            # Limit to 10 files
ctxpack pack --max-bytes 50000         # Limit to 50KB
ctxpack pack --extensions .py,.js      # Only Python and JavaScript
ctxpack pack --include-tests           # Include test files
ctxpack pack --mode smart              # Use import graph analysis
ctxpack pack --out context.md          # Output to file
ctxpack pack --verbose                 # Show scoring details
```

### `ctxpack watch [PATH]`

Watches for file changes and auto-regenerates the context package.

```bash
ctxpack watch --out context.md         # Watch and output to file
ctxpack watch --debounce 2.0           # Wait 2 seconds after changes
```

## Configuration

After running `ctxpack init`, you can customize `.ctxpack/config.toml`:

```toml
[pack]
max_files = 20
max_bytes = 100000
extensions = [".py", ".ts", ".js", ".md", ".rs", ".go"]
exclude_tests = true
mode = "simple"

[scoring]
recency_weight = 0.7
size_weight = 0.3
```

## Contributing

1.  Clone the repository.
2.  Install dependencies: `pip install -e ".[dev]"`
3.  Run tests: `pytest`

## License

MIT
