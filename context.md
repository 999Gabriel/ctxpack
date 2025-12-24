# Context Package: ctxpack

**Generated:** 2025-12-24T16:27:15+00:00
**Mode:** simple
**Files scanned:** 19
**Files selected:** 14
**Total size:** 59.1 KB

## Selection Rationale

| File | Score | Reason |
|------|-------|--------|
| `src/ctxpack/__main__.py` | 1.00 | recently modified, small file |
| `src/ctxpack/__init__.py` | 1.00 | recently modified, small file |
| `.pytest_cache/README.md` | 1.00 | recently modified, small file |
| `pyproject.toml` | 0.99 | recently modified, small file |
| `README.md` | 0.98 | recently modified, small file |
| `src/ctxpack/output.py` | 0.98 | recently modified, small file |
| `src/ctxpack/scanner.py` | 0.98 | recently modified, small file |
| `src/ctxpack/ranker.py` | 0.97 | recently modified, small file |
| `src/ctxpack/watcher.py` | 0.97 | recently modified, small file |
| `src/ctxpack/utils.py` | 0.96 | recently modified, small file |
| `src/ctxpack/graph.py` | 0.96 | recently modified, small file |
| `src/ctxpack/ignore.py` | 0.95 | recently modified, small file |
| `src/ctxpack/config.py` | 0.95 | recently modified, small file |
| `src/ctxpack/cli.py` | 0.93 | recently modified, small file |

---

## src/ctxpack/__main__.py

```python
"""Entry point for python -m ctxpack."""

from ctxpack.cli import app

if __name__ == "__main__":
    app()
```

---

## src/ctxpack/__init__.py

```python
"""ctxpack - Automatically gather project context for LLMs."""

__version__ = "0.1.0"
__all__ = ["__version__"]
```

---

## .pytest_cache/README.md

```markdown
# pytest cache directory #

This directory contains data from the pytest's cache plugin,
which provides the `--lf` and `--ff` options, as well as the `cache` fixture.

**Do not** commit this to version control.

See [the docs](https://docs.pytest.org/en/stable/how-to/cache.html) for more information.
```

---

## pyproject.toml

```toml
[build-system]
requires = ["setuptools>=61.0", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "ctxpack"
version = "0.1.0"
description = "Automatically gather project context and generate Markdown prompt packages for LLMs"
readme = "README.md"
license = {text = "MIT"}
requires-python = ">=3.11"
authors = [
    {name = "Gabriel", email = "gabriel@example.com"}
]
keywords = ["llm", "context", "cli", "markdown", "developer-tools"]
classifiers = [
    "Development Status :: 3 - Alpha",
    "Environment :: Console",
    "Intended Audience :: Developers",
    "License :: OSI Approved :: MIT License",
    "Operating System :: OS Independent",
    "Programming Language :: Python :: 3",
    "Programming Language :: Python :: 3.11",
    "Programming Language :: Python :: 3.12",
    "Topic :: Software Development :: Documentation",
    "Topic :: Text Processing :: Markup :: Markdown",
]
dependencies = [
    "typer>=0.9.0",
    "watchdog>=3.0.0",
    "rich>=13.0.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=7.0.0",
    "pytest-cov>=4.0.0",
]

[project.scripts]
ctxpack = "ctxpack.cli:app"

[project.urls]
Homepage = "https://github.com/gabriel/ctxpack"
Repository = "https://github.com/gabriel/ctxpack"

[tool.setuptools.packages.find]
where = ["src"]

[tool.pytest.ini_options]
testpaths = ["tests"]
pythonpath = ["src"]
```

---

## README.md

```markdown
# ctxpack

**Automatically gather project context and generate Markdown prompt packages for LLMs.**

Stop manually copy-pasting files into ChatGPT. `ctxpack` intelligently selects the most relevant files from your project and packages them into a single Markdown document ready for any LLM.

## Installation

```bash
pip install ctxpack
```

## Quick Start

```bash
# Initialize ctxpack in your project
cd my-project
ctxpack init

# Generate a context package
ctxpack pack

# Generate with smart mode (import/reference analysis)
ctxpack pack --mode smart

# Watch for changes and auto-regenerate
ctxpack watch --out context.md
```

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
extensions = [".py", ".ts", ".js", ".md"]
exclude_tests = true
mode = "simple"

[scoring]
recency_weight = 0.7
size_weight = 0.3
```

## Selection Modes

- **Simple mode** (default): Ranks files by recency and size
- **Smart mode**: Adds import/reference graph analysis to boost frequently-used files

## License

MIT
```

---

## src/ctxpack/output.py

```python
"""Markdown output generation for ctxpack."""

from __future__ import annotations

from datetime import datetime, timezone
from pathlib import Path

from ctxpack.config import Config
from ctxpack.ranker import ScoredFile
from ctxpack.utils import format_bytes, get_language_for_extension, get_project_name, safe_read_file


def generate_markdown(
    root: Path,
    selected_files: list[ScoredFile],
    total_scanned: int,
    config: Config,
    verbose: bool = False,
) -> str:
    """Generate Markdown context package.
    
    Args:
        root: Project root directory
        selected_files: List of selected files with scores
        total_scanned: Total files scanned
        config: Configuration used
        verbose: Include detailed scoring information
        
    Returns:
        Markdown string
    """
    lines: list[str] = []
    
    # Header
    project_name = get_project_name(root)
    timestamp = datetime.now(timezone.utc).isoformat(timespec="seconds")
    total_size = sum(sf.file_info.size for sf in selected_files)
    
    lines.append(f"# Context Package: {project_name}")
    lines.append("")
    lines.append(f"**Generated:** {timestamp}")
    lines.append(f"**Mode:** {config.mode}")
    lines.append(f"**Files scanned:** {total_scanned}")
    lines.append(f"**Files selected:** {len(selected_files)}")
    lines.append(f"**Total size:** {format_bytes(total_size)}")
    lines.append("")
    
    # Selection rationale table
    if selected_files:
        lines.append("## Selection Rationale")
        lines.append("")
        
        if verbose:
            lines.append("| File | Score | Recency | Size | Reason |")
            lines.append("|------|-------|---------|------|--------|")
            for sf in selected_files:
                recency = sf.score_breakdown.get("recency", 0)
                size = sf.score_breakdown.get("size", 0)
                lines.append(
                    f"| `{sf.path}` | {sf.score:.2f} | {recency:.2f} | {size:.2f} | {sf.reason} |"
                )
        else:
            lines.append("| File | Score | Reason |")
            lines.append("|------|-------|--------|")
            for sf in selected_files:
                lines.append(f"| `{sf.path}` | {sf.score:.2f} | {sf.reason} |")
        
        lines.append("")
    
    # File contents
    lines.append("---")
    lines.append("")
    
    for sf in selected_files:
        file_path = sf.file_info.path
        rel_path = sf.path
        
        lines.append(f"## {rel_path}")
        lines.append("")
        
        # Read file content
        content = safe_read_file(file_path)
        if content is None:
            lines.append("*Unable to read file*")
            lines.append("")
            continue
        
        # Get language for syntax highlighting
        lang = get_language_for_extension(sf.file_info.extension)
        
        # Add fenced code block
        lines.append(f"```{lang}")
        # Ensure content doesn't end with extra newlines
        lines.append(content.rstrip())
        lines.append("```")
        lines.append("")
        lines.append("---")
        lines.append("")
    
    return "\n".join(lines)


def write_output(
    markdown: str,
    output_path: Path | None = None,
) -> None:
    """Write markdown output to file or stdout.
    
    Args:
        markdown: Markdown content
        output_path: Output file path (None for stdout)
    """
    if output_path is None:
        print(markdown)
    else:
        with open(output_path, "w", encoding="utf-8") as f:
            f.write(markdown)
```

---

## src/ctxpack/scanner.py

```python
"""File scanning and discovery for ctxpack."""

from __future__ import annotations

import os
import time
from dataclasses import dataclass
from pathlib import Path
from typing import Generator

from ctxpack.config import Config
from ctxpack.ignore import IgnoreMatcher
from ctxpack.utils import is_binary_file, is_test_file


@dataclass
class FileInfo:
    """Information about a discovered file."""
    
    path: Path
    relative_path: str
    size: int
    modified_time: float
    extension: str
    is_test: bool
    
    @property
    def age_hours(self) -> float:
        """Get age in hours since last modification."""
        return (time.time() - self.modified_time) / 3600


def scan_directory(
    root: Path,
    config: Config,
    ignore_matcher: IgnoreMatcher,
    max_scan: int = 10_000,
) -> Generator[FileInfo, None, None]:
    """Scan directory for relevant files.
    
    Args:
        root: Root directory to scan
        config: Configuration with extension filters
        ignore_matcher: Ignore pattern matcher
        max_scan: Maximum files to scan (prevents runaway)
        
    Yields:
        FileInfo for each discovered file
    """
    root = root.resolve()
    extensions = set(config.extensions)
    seen_inodes: set[int] = set()
    file_count = 0
    
    # Use os.walk for iterative traversal (no recursion limit)
    for dirpath, dirnames, filenames in os.walk(root, followlinks=False):
        current = Path(dirpath)
        
        # Filter out ignored directories (in-place modification)
        dirnames[:] = [
            d for d in dirnames
            if not ignore_matcher.is_ignored(current / d, root)
        ]
        
        for filename in filenames:
            if file_count >= max_scan:
                return
            
            filepath = current / filename
            
            # Skip if ignored
            if ignore_matcher.is_ignored(filepath, root):
                continue
            
            # Get file extension
            ext = filepath.suffix.lower()
            if not ext or ext not in extensions:
                continue
            
            try:
                stat = filepath.stat()
                
                # Skip symlink loops via inode tracking
                if stat.st_ino in seen_inodes:
                    continue
                seen_inodes.add(stat.st_ino)
                
                # Skip empty files
                if stat.st_size == 0:
                    continue
                
                # Skip binary files
                if is_binary_file(filepath):
                    continue
                
                file_count += 1
                
                yield FileInfo(
                    path=filepath,
                    relative_path=str(filepath.relative_to(root)),
                    size=stat.st_size,
                    modified_time=stat.st_mtime,
                    extension=ext,
                    is_test=is_test_file(filepath),
                )
                
            except (OSError, IOError):
                # Skip files we can't stat
                continue


def filter_files(
    files: list[FileInfo],
    config: Config,
) -> list[FileInfo]:
    """Filter files based on configuration.
    
    Args:
        files: List of FileInfo objects
        config: Configuration with filter settings
        
    Returns:
        Filtered list of FileInfo
    """
    result = files.copy()
    
    # Filter out test files if configured
    if config.exclude_tests:
        result = [f for f in result if not f.is_test]
    
    return result
```

---

## src/ctxpack/ranker.py

```python
"""File ranking and selection for ctxpack."""

from __future__ import annotations

import time
from dataclasses import dataclass
from typing import Any

from ctxpack.config import Config
from ctxpack.graph import ImportGraph
from ctxpack.scanner import FileInfo


@dataclass
class ScoredFile:
    """A file with its calculated score and breakdown."""
    
    file_info: FileInfo
    score: float
    score_breakdown: dict[str, float]
    reason: str
    
    @property
    def path(self) -> str:
        return self.file_info.relative_path


def calculate_recency_score(file_info: FileInfo, max_age_hours: float = 168.0) -> float:
    """Calculate recency score (higher = more recent).
    
    Args:
        file_info: File information
        max_age_hours: Max age to consider (default: 1 week)
        
    Returns:
        Score between 0.0 and 1.0
    """
    age = file_info.age_hours
    if age >= max_age_hours:
        return 0.0
    return 1.0 - (age / max_age_hours)


def calculate_size_score(file_info: FileInfo, max_size: int = 50_000) -> float:
    """Calculate size score (higher = smaller file).
    
    Smaller files are often more relevant (config, main entry points).
    
    Args:
        file_info: File information
        max_size: Max size to consider (default: 50KB)
        
    Returns:
        Score between 0.0 and 1.0
    """
    size = file_info.size
    if size >= max_size:
        return 0.0
    return 1.0 - (size / max_size)


def rank_files_simple(
    files: list[FileInfo],
    config: Config,
) -> list[ScoredFile]:
    """Rank files using simple mode (recency + size).
    
    Args:
        files: List of FileInfo objects
        config: Configuration with scoring weights
        
    Returns:
        List of ScoredFile sorted by score descending
    """
    scored = []
    
    for file_info in files:
        recency = calculate_recency_score(file_info)
        size = calculate_size_score(file_info)
        
        score = (
            config.recency_weight * recency +
            config.size_weight * size
        )
        
        breakdown = {
            "recency": recency,
            "size": size,
        }
        
        # Generate reason string
        reasons = []
        if recency > 0.7:
            reasons.append("recently modified")
        elif recency > 0.3:
            reasons.append("modified this week")
        if size > 0.7:
            reasons.append("small file")
        
        reason = ", ".join(reasons) if reasons else "standard"
        
        scored.append(ScoredFile(
            file_info=file_info,
            score=score,
            score_breakdown=breakdown,
            reason=reason,
        ))
    
    # Sort by score descending
    scored.sort(key=lambda x: x.score, reverse=True)
    return scored


def rank_files_smart(
    files: list[FileInfo],
    config: Config,
    graph: ImportGraph,
) -> list[ScoredFile]:
    """Rank files using smart mode (adds import graph boost).
    
    Args:
        files: List of FileInfo objects
        config: Configuration with scoring settings
        graph: Import relationship graph
        
    Returns:
        List of ScoredFile sorted by score descending
    """
    # Start with simple scoring
    scored = rank_files_simple(files, config)
    
    # Add graph-based boosts
    for sf in scored:
        rel_path = sf.file_info.relative_path.replace("\\", "/")
        
        import_count = graph.get_import_count(rel_path)
        imported_by_count = graph.get_imported_by_count(rel_path)
        
        import_boost = config.import_boost * min(import_count, 10)  # Cap at 10
        ref_boost = config.reference_boost * min(imported_by_count, 20)  # Cap at 20
        
        sf.score += import_boost + ref_boost
        sf.score_breakdown["imports"] = import_count
        sf.score_breakdown["imported_by"] = imported_by_count
        sf.score_breakdown["import_boost"] = import_boost
        sf.score_breakdown["ref_boost"] = ref_boost
        
        # Update reason
        if imported_by_count >= 5:
            sf.reason += f", core file (imported by {imported_by_count})"
        elif imported_by_count >= 2:
            sf.reason += f", used by {imported_by_count} files"
    
    # Re-sort by updated scores
    scored.sort(key=lambda x: x.score, reverse=True)
    return scored


def select_top_files(
    scored_files: list[ScoredFile],
    max_files: int,
    max_bytes: int,
) -> list[ScoredFile]:
    """Select top files within limits.
    
    Args:
        scored_files: Sorted list of ScoredFile
        max_files: Maximum number of files
        max_bytes: Maximum total bytes
        
    Returns:
        Selected files within limits
    """
    selected = []
    total_bytes = 0
    
    for sf in scored_files:
        if len(selected) >= max_files:
            break
        
        file_size = sf.file_info.size
        if total_bytes + file_size > max_bytes:
            # Skip this file but continue looking for smaller ones
            continue
        
        selected.append(sf)
        total_bytes += file_size
    
    return selected
```

---

## src/ctxpack/watcher.py

```python
"""File watching with debouncing for ctxpack watch mode."""

from __future__ import annotations

import threading
import time
from pathlib import Path
from typing import Callable

from watchdog.events import FileSystemEvent, FileSystemEventHandler
from watchdog.observers import Observer

from ctxpack.config import Config
from ctxpack.ignore import IgnoreMatcher


class DebouncedHandler(FileSystemEventHandler):
    """File system event handler with debouncing."""
    
    def __init__(
        self,
        root: Path,
        config: Config,
        ignore_matcher: IgnoreMatcher,
        callback: Callable[[list[str]], None],
    ) -> None:
        """Initialize the handler.
        
        Args:
            root: Root directory being watched
            config: Configuration with debounce settings
            ignore_matcher: Pattern matcher for ignoring files
            callback: Function to call after debounce with list of changed paths
        """
        super().__init__()
        self.root = root
        self.config = config
        self.ignore_matcher = ignore_matcher
        self.callback = callback
        
        self._pending_changes: set[str] = set()
        self._timer: threading.Timer | None = None
        self._lock = threading.Lock()
    
    def _should_ignore(self, path: str) -> bool:
        """Check if path should be ignored."""
        p = Path(path)
        
        # Ignore directories
        if p.is_dir():
            return True
        
        # Check ignore patterns
        if self.ignore_matcher.is_ignored(p, self.root):
            return True
        
        # Check extension
        ext = p.suffix.lower()
        if ext not in self.config.extensions:
            return True
        
        return False
    
    def _schedule_callback(self) -> None:
        """Schedule callback after debounce delay."""
        with self._lock:
            # Cancel existing timer
            if self._timer is not None:
                self._timer.cancel()
            
            # Schedule new timer
            self._timer = threading.Timer(
                self.config.debounce_seconds,
                self._fire_callback,
            )
            self._timer.start()
    
    def _fire_callback(self) -> None:
        """Fire the callback with pending changes."""
        with self._lock:
            changes = list(self._pending_changes)
            self._pending_changes.clear()
            self._timer = None
        
        if changes:
            self.callback(changes)
    
    def on_modified(self, event: FileSystemEvent) -> None:
        """Handle file modification events."""
        if self._should_ignore(event.src_path):
            return
        
        with self._lock:
            self._pending_changes.add(event.src_path)
        
        self._schedule_callback()
    
    def on_created(self, event: FileSystemEvent) -> None:
        """Handle file creation events."""
        if self._should_ignore(event.src_path):
            return
        
        with self._lock:
            self._pending_changes.add(event.src_path)
        
        self._schedule_callback()
    
    def on_deleted(self, event: FileSystemEvent) -> None:
        """Handle file deletion events."""
        # Still trigger repack on deletion
        if event.is_directory:
            return
        
        with self._lock:
            self._pending_changes.add(event.src_path)
        
        self._schedule_callback()
    
    def stop(self) -> None:
        """Stop any pending timers."""
        with self._lock:
            if self._timer is not None:
                self._timer.cancel()
                self._timer = None


class FileWatcher:
    """Watches directory for changes and triggers repacking."""
    
    def __init__(
        self,
        root: Path,
        config: Config,
        ignore_matcher: IgnoreMatcher,
        on_change: Callable[[list[str]], None],
    ) -> None:
        """Initialize the watcher.
        
        Args:
            root: Directory to watch
            config: Configuration
            ignore_matcher: Ignore pattern matcher
            on_change: Callback for changes (receives list of changed paths)
        """
        self.root = root.resolve()
        self.config = config
        self.ignore_matcher = ignore_matcher
        self.on_change = on_change
        
        self._observer: Observer | None = None
        self._handler: DebouncedHandler | None = None
    
    def start(self) -> None:
        """Start watching for file changes."""
        self._handler = DebouncedHandler(
            self.root,
            self.config,
            self.ignore_matcher,
            self.on_change,
        )
        
        self._observer = Observer()
        self._observer.schedule(
            self._handler,
            str(self.root),
            recursive=True,
        )
        self._observer.start()
    
    def stop(self) -> None:
        """Stop watching."""
        if self._handler is not None:
            self._handler.stop()
        
        if self._observer is not None:
            self._observer.stop()
            self._observer.join(timeout=2.0)
    
    def wait(self) -> None:
        """Block until interrupted."""
        if self._observer is not None:
            try:
                while self._observer.is_alive():
                    self._observer.join(timeout=1.0)
            except KeyboardInterrupt:
                pass
```

---

## src/ctxpack/utils.py

```python
"""Utility functions for ctxpack."""

from __future__ import annotations

import os
from pathlib import Path

# Extension to language mapping for syntax highlighting
EXTENSION_LANGUAGE_MAP: dict[str, str] = {
    ".py": "python",
    ".pyi": "python",
    ".js": "javascript",
    ".jsx": "javascript",
    ".ts": "typescript",
    ".tsx": "typescript",
    ".java": "java",
    ".go": "go",
    ".rs": "rust",
    ".rb": "ruby",
    ".php": "php",
    ".c": "c",
    ".cpp": "cpp",
    ".cc": "cpp",
    ".h": "c",
    ".hpp": "cpp",
    ".cs": "csharp",
    ".swift": "swift",
    ".kt": "kotlin",
    ".kts": "kotlin",
    ".scala": "scala",
    ".sh": "bash",
    ".bash": "bash",
    ".zsh": "zsh",
    ".fish": "fish",
    ".ps1": "powershell",
    ".sql": "sql",
    ".html": "html",
    ".htm": "html",
    ".css": "css",
    ".scss": "scss",
    ".sass": "sass",
    ".less": "less",
    ".json": "json",
    ".yaml": "yaml",
    ".yml": "yaml",
    ".toml": "toml",
    ".xml": "xml",
    ".md": "markdown",
    ".markdown": "markdown",
    ".rst": "rst",
    ".txt": "text",
    ".dockerfile": "dockerfile",
    ".vue": "vue",
    ".svelte": "svelte",
}


def get_language_for_extension(ext: str) -> str:
    """Get the language identifier for syntax highlighting based on file extension.
    
    Args:
        ext: File extension including the dot (e.g., '.py')
        
    Returns:
        Language identifier for markdown code blocks
    """
    return EXTENSION_LANGUAGE_MAP.get(ext.lower(), "text")


def format_bytes(size: int) -> str:
    """Format byte size to human-readable string.
    
    Args:
        size: Size in bytes
        
    Returns:
        Human-readable size string (e.g., '1.5 KB')
    """
    if size < 1024:
        return f"{size} B"
    elif size < 1024 * 1024:
        return f"{size / 1024:.1f} KB"
    elif size < 1024 * 1024 * 1024:
        return f"{size / (1024 * 1024):.1f} MB"
    else:
        return f"{size / (1024 * 1024 * 1024):.1f} GB"


def is_binary_file(path: Path, sample_size: int = 8192) -> bool:
    """Detect if a file is binary by checking for null bytes.
    
    Args:
        path: Path to the file
        sample_size: Number of bytes to sample from the beginning
        
    Returns:
        True if file appears to be binary
    """
    try:
        with open(path, "rb") as f:
            chunk = f.read(sample_size)
            # Check for null bytes - strong indicator of binary
            if b"\x00" in chunk:
                return True
            # Check for high ratio of non-text bytes
            text_chars = bytearray({7, 8, 9, 10, 12, 13, 27} | set(range(0x20, 0x100)) - {0x7f})
            non_text = sum(1 for byte in chunk if byte not in text_chars)
            if len(chunk) > 0 and non_text / len(chunk) > 0.30:
                return True
        return False
    except (OSError, IOError):
        return True


def safe_read_file(path: Path) -> str | None:
    """Safely read a file with encoding fallback.
    
    Args:
        path: Path to the file
        
    Returns:
        File contents as string, or None if unreadable
    """
    encodings = ["utf-8", "utf-8-sig", "latin-1", "cp1252"]
    
    for encoding in encodings:
        try:
            with open(path, "r", encoding=encoding) as f:
                return f.read()
        except UnicodeDecodeError:
            continue
        except (OSError, IOError):
            return None
    
    return None


def is_test_file(path: Path) -> bool:
    """Detect if a file is a test file based on naming conventions.
    
    Args:
        path: Path to the file
        
    Returns:
        True if file appears to be a test file
    """
    name = path.name.lower()
    parts = [p.lower() for p in path.parts]
    
    # Check filename patterns
    test_patterns = [
        name.startswith("test_"),
        name.endswith("_test.py"),
        name.endswith(".test.js"),
        name.endswith(".test.ts"),
        name.endswith(".test.jsx"),
        name.endswith(".test.tsx"),
        name.endswith(".spec.js"),
        name.endswith(".spec.ts"),
        name.endswith(".spec.jsx"),
        name.endswith(".spec.tsx"),
        name == "conftest.py",
    ]
    
    # Check directory patterns
    test_dirs = ["test", "tests", "__tests__", "spec", "specs"]
    dir_match = any(d in parts for d in test_dirs)
    
    return any(test_patterns) or dir_match


def get_project_name(path: Path) -> str:
    """Get project name from path, preferring common config files.
    
    Args:
        path: Root path of the project
        
    Returns:
        Project name string
    """
    # Try common project files
    for config_file in ["package.json", "pyproject.toml", "Cargo.toml", "go.mod"]:
        config_path = path / config_file
        if config_path.exists():
            try:
                content = safe_read_file(config_path)
                if content:
                    # Simple extraction - just get the name field
                    if config_file == "package.json":
                        import json
                        data = json.loads(content)
                        if "name" in data:
                            return data["name"]
                    elif "name" in content:
                        # Basic TOML parsing for name
                        for line in content.split("\n"):
                            if line.strip().startswith("name"):
                                parts = line.split("=", 1)
                                if len(parts) == 2:
                                    return parts[1].strip().strip('"\'')
            except Exception:
                pass
    
    # Fall back to directory name
    return path.resolve().name
```

---

## src/ctxpack/graph.py

```python
"""Import/reference graph building for smart mode."""

from __future__ import annotations

import os
import re
from collections import defaultdict
from dataclasses import dataclass, field
from pathlib import Path

from ctxpack.scanner import FileInfo
from ctxpack.utils import safe_read_file


@dataclass
class ImportGraph:
    """Graph of import/reference relationships between files."""
    
    # file path -> list of files it imports
    imports: dict[str, list[str]] = field(default_factory=lambda: defaultdict(list))
    
    # file path -> list of files that import it
    imported_by: dict[str, list[str]] = field(default_factory=lambda: defaultdict(list))
    
    def get_import_count(self, path: str) -> int:
        """Get number of files this file imports."""
        return len(self.imports.get(path, []))
    
    def get_imported_by_count(self, path: str) -> int:
        """Get number of files that import this file."""
        return len(self.imported_by.get(path, []))


# Python import patterns
PYTHON_IMPORT_RE = re.compile(
    r'^(?:from\s+([\w.]+)\s+import|import\s+([\w.]+))',
    re.MULTILINE
)

# JavaScript/TypeScript import patterns
JS_IMPORT_RE = re.compile(
    r'''(?:import\s+.*?\s+from\s+['"]([^'"]+)['"]|require\s*\(\s*['"]([^'"]+)['"]\s*\))''',
    re.MULTILINE
)


def parse_python_imports(content: str) -> list[str]:
    """Extract import module names from Python source.
    
    Args:
        content: Python source code
        
    Returns:
        List of imported module names
    """
    imports = []
    for match in PYTHON_IMPORT_RE.finditer(content):
        module = match.group(1) or match.group(2)
        if module:
            # Get the top-level module name
            top_module = module.split(".")[0]
            imports.append(top_module)
    return imports


def parse_js_imports(content: str) -> list[str]:
    """Extract import paths from JavaScript/TypeScript source.
    
    Args:
        content: JS/TS source code
        
    Returns:
        List of imported paths
    """
    imports = []
    for match in JS_IMPORT_RE.finditer(content):
        path = match.group(1) or match.group(2)
        if path:
            # Only consider relative imports
            if path.startswith("."):
                imports.append(path)
    return imports


def resolve_python_import(
    importing_file: Path,
    module_name: str,
    project_root: Path,
    all_files: set[str],
) -> str | None:
    """Resolve a Python import to a file path.
    
    Args:
        importing_file: Path of the file doing the import
        module_name: Module name being imported
        project_root: Project root directory
        all_files: Set of relative paths of all files
        
    Returns:
        Resolved relative path or None
    """
    # Try as a direct file
    candidates = [
        f"{module_name}.py",
        f"{module_name}/__init__.py",
        str(importing_file.parent.relative_to(project_root) / f"{module_name}.py"),
    ]
    
    for candidate in candidates:
        normalized = candidate.replace(os.sep, "/")
        if normalized in all_files:
            return normalized
    
    return None


def resolve_js_import(
    importing_file: Path,
    import_path: str,
    project_root: Path,
    all_files: set[str],
) -> str | None:
    """Resolve a JS/TS import to a file path.
    
    Args:
        importing_file: Path of the file doing the import
        import_path: Import path (e.g., './utils')
        project_root: Project root directory
        all_files: Set of relative paths of all files
        
    Returns:
        Resolved relative path or None
    """
    # Resolve relative to importing file's directory
    importing_dir = importing_file.parent
    resolved = (importing_dir / import_path).resolve()
    
    try:
        rel_path = resolved.relative_to(project_root)
    except ValueError:
        return None
    
    rel_str = str(rel_path).replace(os.sep, "/")
    
    # Try with various extensions
    extensions = [".ts", ".tsx", ".js", ".jsx", "/index.ts", "/index.tsx", "/index.js", "/index.jsx"]
    
    # Check exact match first
    if rel_str in all_files:
        return rel_str
    
    # Try with extensions
    for ext in extensions:
        candidate = rel_str + ext
        if candidate in all_files:
            return candidate
    
    return None


def build_import_graph(
    files: list[FileInfo],
    project_root: Path,
) -> ImportGraph:
    """Build import/reference graph from file list.
    
    Args:
        files: List of FileInfo objects
        project_root: Project root directory
        
    Returns:
        ImportGraph instance
    """
    graph = ImportGraph()
    all_files = {f.relative_path.replace(os.sep, "/") for f in files}
    file_by_path = {f.relative_path.replace(os.sep, "/"): f for f in files}
    
    for file_info in files:
        content = safe_read_file(file_info.path)
        if content is None:
            continue
        
        rel_path = file_info.relative_path.replace(os.sep, "/")
        ext = file_info.extension.lower()
        
        # Parse imports based on language
        if ext in (".py", ".pyi"):
            imports = parse_python_imports(content)
            for module in imports:
                resolved = resolve_python_import(
                    file_info.path, module, project_root, all_files
                )
                if resolved and resolved != rel_path:
                    graph.imports[rel_path].append(resolved)
                    graph.imported_by[resolved].append(rel_path)
        
        elif ext in (".js", ".jsx", ".ts", ".tsx"):
            imports = parse_js_imports(content)
            for import_path in imports:
                resolved = resolve_js_import(
                    file_info.path, import_path, project_root, all_files
                )
                if resolved and resolved != rel_path:
                    graph.imports[rel_path].append(resolved)
                    graph.imported_by[resolved].append(rel_path)
    
    return graph
```

---

## src/ctxpack/ignore.py

```python
"""Gitignore-style pattern matching for ctxpack."""

from __future__ import annotations

import fnmatch
import os
import re
from dataclasses import dataclass, field
from pathlib import Path


@dataclass
class IgnorePattern:
    """A single ignore pattern with metadata."""
    
    pattern: str
    is_negation: bool = False
    is_dir_only: bool = False
    is_anchored: bool = False
    regex: re.Pattern | None = field(default=None, repr=False)
    
    def __post_init__(self) -> None:
        """Compile the pattern to regex."""
        self.regex = self._compile_pattern()
    
    def _compile_pattern(self) -> re.Pattern:
        """Convert gitignore pattern to regex."""
        pattern = self.pattern
        
        # Handle directory-only patterns (trailing /)
        if pattern.endswith("/"):
            pattern = pattern[:-1]
            self.is_dir_only = True
        
        # Handle negation
        if pattern.startswith("!"):
            pattern = pattern[1:]
            self.is_negation = True
        
        # Handle anchored patterns (starting with / or containing /)
        if pattern.startswith("/"):
            pattern = pattern[1:]
            self.is_anchored = True
        elif "/" in pattern and not pattern.startswith("**/"):
            self.is_anchored = True
        
        # Convert gitignore glob to regex
        regex_pattern = self._glob_to_regex(pattern)
        
        return re.compile(regex_pattern)
    
    def _glob_to_regex(self, pattern: str) -> str:
        """Convert a gitignore glob pattern to regex.
        
        Args:
            pattern: Gitignore-style pattern
            
        Returns:
            Regex pattern string
        """
        # Escape special regex chars except glob chars
        i = 0
        n = len(pattern)
        result = []
        
        while i < n:
            c = pattern[i]
            if c == "*":
                if i + 1 < n and pattern[i + 1] == "*":
                    # ** matches everything including /
                    if i + 2 < n and pattern[i + 2] == "/":
                        result.append("(?:.*/)?")
                        i += 3
                        continue
                    else:
                        result.append(".*")
                        i += 2
                        continue
                else:
                    # * matches everything except /
                    result.append("[^/]*")
            elif c == "?":
                result.append("[^/]")
            elif c == "[":
                # Character class
                j = i + 1
                if j < n and pattern[j] == "!":
                    j += 1
                if j < n and pattern[j] == "]":
                    j += 1
                while j < n and pattern[j] != "]":
                    j += 1
                if j >= n:
                    result.append("\\[")
                else:
                    stuff = pattern[i + 1:j]
                    if stuff.startswith("!"):
                        stuff = "^" + stuff[1:]
                    elif stuff.startswith("^"):
                        stuff = "\\" + stuff
                    result.append(f"[{stuff}]")
                    i = j
            elif c in ".^$+{}\\|()":
                result.append("\\" + c)
            else:
                result.append(c)
            i += 1
        
        return "^" + "".join(result) + "$"
    
    def matches(self, path: str, is_dir: bool = False) -> bool:
        """Check if the path matches this pattern.
        
        Args:
            path: Relative path to check (using / separators)
            is_dir: Whether the path is a directory
            
        Returns:
            True if path matches
        """
        if self.is_dir_only and not is_dir:
            return False
        
        if self.regex is None:
            return False
        
        # For anchored patterns, match from root
        if self.is_anchored:
            return bool(self.regex.match(path))
        
        # For non-anchored patterns, try matching at any level
        parts = path.split("/")
        for i in range(len(parts)):
            subpath = "/".join(parts[i:])
            if self.regex.match(subpath):
                return True
        
        return False


class IgnoreMatcher:
    """Matches paths against gitignore-style patterns."""
    
    # Always ignored, regardless of .ctxpackignore
    ALWAYS_IGNORE = [".git/", ".ctxpack/"]
    
    def __init__(self, patterns: list[str] | None = None) -> None:
        """Initialize the matcher with patterns.
        
        Args:
            patterns: List of gitignore-style patterns
        """
        self.patterns: list[IgnorePattern] = []
        
        # Add always-ignore patterns first
        for p in self.ALWAYS_IGNORE:
            self.patterns.append(IgnorePattern(p))
        
        # Add user patterns
        if patterns:
            for p in patterns:
                p = p.strip()
                if p and not p.startswith("#"):
                    self.patterns.append(IgnorePattern(p))
    
    @classmethod
    def from_file(cls, path: Path) -> IgnoreMatcher:
        """Load patterns from an ignore file.
        
        Args:
            path: Path to ignore file
            
        Returns:
            IgnoreMatcher instance
        """
        patterns = []
        if path.exists():
            try:
                with open(path, "r", encoding="utf-8") as f:
                    patterns = f.read().splitlines()
            except (OSError, IOError):
                pass
        return cls(patterns)
    
    @classmethod
    def from_directory(cls, directory: Path) -> IgnoreMatcher:
        """Load .ctxpackignore from a directory.
        
        Args:
            directory: Directory to search for .ctxpackignore
            
        Returns:
            IgnoreMatcher instance
        """
        ignore_file = directory / ".ctxpackignore"
        return cls.from_file(ignore_file)
    
    def is_ignored(self, path: Path, root: Path) -> bool:
        """Check if a path should be ignored.
        
        Args:
            path: Absolute path to check
            root: Root directory for relative path calculation
            
        Returns:
            True if path should be ignored
        """
        try:
            rel_path = path.relative_to(root)
        except ValueError:
            return False
        
        # Normalize to forward slashes
        rel_str = str(rel_path).replace(os.sep, "/")
        is_dir = path.is_dir()
        
        # Check patterns in order (later patterns can override earlier ones)
        ignored = False
        for pattern in self.patterns:
            if pattern.matches(rel_str, is_dir):
                if pattern.is_negation:
                    ignored = False
                else:
                    ignored = True
        
        return ignored
    
    def add_pattern(self, pattern: str) -> None:
        """Add a pattern to the matcher.
        
        Args:
            pattern: Gitignore-style pattern
        """
        pattern = pattern.strip()
        if pattern and not pattern.startswith("#"):
            self.patterns.append(IgnorePattern(pattern))
```

---

## src/ctxpack/config.py

```python
"""Configuration management for ctxpack."""

from __future__ import annotations

import tomllib
from dataclasses import dataclass, field
from pathlib import Path
from typing import Any


# Default extensions to include
DEFAULT_EXTENSIONS = [
    ".py", ".pyi",
    ".js", ".jsx", ".ts", ".tsx",
    ".java", ".kt", ".scala",
    ".go",
    ".rs",
    ".rb",
    ".php",
    ".c", ".cpp", ".cc", ".h", ".hpp",
    ".cs",
    ".swift",
    ".md", ".mdx",
    ".json", ".yaml", ".yml", ".toml",
    ".sql",
    ".sh", ".bash",
    ".html", ".css", ".scss",
    ".vue", ".svelte",
]

# Default ignore patterns for .ctxpackignore
DEFAULT_IGNORE_PATTERNS = """\
# Version control
.git/
.svn/
.hg/

# Dependencies
node_modules/
vendor/
.venv/
venv/
env/
__pycache__/
*.pyc
.eggs/
*.egg-info/

# Build outputs
dist/
build/
target/
out/
.next/
.nuxt/
.output/
coverage/

# IDE/Editor
.idea/
.vscode/
*.swp
*.swo
*~
.project
.classpath
.settings/

# OS files
.DS_Store
Thumbs.db
Desktop.ini

# Package lock files
package-lock.json
yarn.lock
pnpm-lock.yaml
Cargo.lock
poetry.lock
Pipfile.lock
composer.lock
Gemfile.lock

# Binary/Media
*.png
*.jpg
*.jpeg
*.gif
*.ico
*.svg
*.webp
*.woff
*.woff2
*.ttf
*.eot
*.otf
*.mp3
*.mp4
*.wav
*.ogg
*.webm
*.avi
*.mov
*.zip
*.tar
*.gz
*.rar
*.7z
*.pdf
*.doc
*.docx
*.xls
*.xlsx
*.ppt
*.pptx

# Logs and databases
*.log
*.sqlite
*.sqlite3
*.db

# Environment
.env
.env.*
!.env.example

# ctxpack
.ctxpack/
"""


@dataclass
class Config:
    """Configuration for ctxpack operations."""
    
    # Pack settings
    max_files: int = 20
    max_bytes: int = 100_000  # 100KB
    extensions: list[str] = field(default_factory=lambda: DEFAULT_EXTENSIONS.copy())
    exclude_tests: bool = True
    mode: str = "simple"  # "simple" or "smart"
    
    # Scoring weights (for simple mode)
    recency_weight: float = 0.7
    size_weight: float = 0.3
    
    # Smart mode settings
    import_boost: float = 0.1
    reference_boost: float = 0.05
    
    # Watch settings
    debounce_seconds: float = 1.0
    
    @classmethod
    def load(cls, directory: Path) -> Config:
        """Load configuration from .ctxpack/config.toml.
        
        Args:
            directory: Project root directory
            
        Returns:
            Config instance (default if no config file)
        """
        config_path = directory / ".ctxpack" / "config.toml"
        
        if not config_path.exists():
            return cls()
        
        try:
            with open(config_path, "rb") as f:
                data = tomllib.load(f)
            return cls.from_dict(data)
        except Exception:
            return cls()
    
    @classmethod
    def from_dict(cls, data: dict[str, Any]) -> Config:
        """Create Config from dictionary.
        
        Args:
            data: Configuration dictionary
            
        Returns:
            Config instance
        """
        config = cls()
        
        pack = data.get("pack", {})
        if "max_files" in pack:
            config.max_files = int(pack["max_files"])
        if "max_bytes" in pack:
            config.max_bytes = int(pack["max_bytes"])
        if "extensions" in pack:
            config.extensions = list(pack["extensions"])
        if "exclude_tests" in pack:
            config.exclude_tests = bool(pack["exclude_tests"])
        if "mode" in pack:
            config.mode = str(pack["mode"])
        
        scoring = data.get("scoring", {})
        if "recency_weight" in scoring:
            config.recency_weight = float(scoring["recency_weight"])
        if "size_weight" in scoring:
            config.size_weight = float(scoring["size_weight"])
        if "import_boost" in scoring:
            config.import_boost = float(scoring["import_boost"])
        if "reference_boost" in scoring:
            config.reference_boost = float(scoring["reference_boost"])
        
        watch = data.get("watch", {})
        if "debounce_seconds" in watch:
            config.debounce_seconds = float(watch["debounce_seconds"])
        
        return config
    
    def to_toml(self) -> str:
        """Convert config to TOML string.
        
        Returns:
            TOML-formatted string
        """
        ext_list = ", ".join(f'"{e}"' for e in self.extensions)
        return f'''\
# ctxpack configuration
# See https://github.com/gabriel/ctxpack for documentation

[pack]
# Maximum number of files to include
max_files = {self.max_files}

# Maximum total output size in bytes
max_bytes = {self.max_bytes}

# File extensions to include
extensions = [{ext_list}]

# Exclude test files (files matching test patterns)
exclude_tests = {str(self.exclude_tests).lower()}

# Selection mode: "simple" (recency + size) or "smart" (adds import analysis)
mode = "{self.mode}"

[scoring]
# Weight for file recency (0.0 to 1.0)
recency_weight = {self.recency_weight}

# Weight for file size - smaller files score higher (0.0 to 1.0)
size_weight = {self.size_weight}

# Boost for files that import other files (smart mode)
import_boost = {self.import_boost}

# Boost for files that are referenced by others (smart mode)
reference_boost = {self.reference_boost}

[watch]
# Seconds to wait after last file change before repacking
debounce_seconds = {self.debounce_seconds}
'''

    def merge_cli_args(
        self,
        max_files: int | None = None,
        max_bytes: int | None = None,
        extensions: str | None = None,
        include_tests: bool = False,
        exclude_tests: bool = False,
        mode: str | None = None,
        debounce: float | None = None,
    ) -> Config:
        """Create new config with CLI arguments merged in.
        
        CLI arguments take precedence over config file values.
        
        Returns:
            New Config instance with merged values
        """
        # Create a copy
        config = Config(
            max_files=self.max_files,
            max_bytes=self.max_bytes,
            extensions=self.extensions.copy(),
            exclude_tests=self.exclude_tests,
            mode=self.mode,
            recency_weight=self.recency_weight,
            size_weight=self.size_weight,
            import_boost=self.import_boost,
            reference_boost=self.reference_boost,
            debounce_seconds=self.debounce_seconds,
        )
        
        if max_files is not None:
            config.max_files = max_files
        if max_bytes is not None:
            config.max_bytes = max_bytes
        if extensions is not None:
            config.extensions = [e.strip() for e in extensions.split(",")]
            # Ensure extensions start with dot
            config.extensions = [
                e if e.startswith(".") else f".{e}"
                for e in config.extensions
            ]
        if include_tests:
            config.exclude_tests = False
        elif exclude_tests:
            config.exclude_tests = True
        if mode is not None:
            config.mode = mode
        if debounce is not None:
            config.debounce_seconds = debounce
        
        return config


def create_default_ignore_file(path: Path) -> None:
    """Create default .ctxpackignore file.
    
    Args:
        path: Path where to create the file
    """
    with open(path, "w", encoding="utf-8") as f:
        f.write(DEFAULT_IGNORE_PATTERNS)


def init_ctxpack(directory: Path, force: bool = False) -> tuple[bool, str]:
    """Initialize ctxpack in a directory.
    
    Args:
        directory: Project root directory
        force: Overwrite existing files
        
    Returns:
        Tuple of (success, message)
    """
    ctxpack_dir = directory / ".ctxpack"
    config_file = ctxpack_dir / "config.toml"
    ignore_file = directory / ".ctxpackignore"
    
    # Check if already initialized
    if ctxpack_dir.exists() and not force:
        return False, f"Already initialized. Use --force to overwrite."
    
    # Create .ctxpack directory
    ctxpack_dir.mkdir(parents=True, exist_ok=True)
    
    # Write config file
    config = Config()
    with open(config_file, "w", encoding="utf-8") as f:
        f.write(config.to_toml())
    
    # Write ignore file
    create_default_ignore_file(ignore_file)
    
    return True, f"Initialized ctxpack in {directory}"
```

---

## src/ctxpack/cli.py

```python
"""CLI commands for ctxpack."""

from __future__ import annotations

from pathlib import Path
from typing import Annotated, Optional

import typer
from rich.console import Console
from rich.panel import Panel
from rich.progress import Progress, SpinnerColumn, TextColumn

from ctxpack import __version__
from ctxpack.config import Config, init_ctxpack
from ctxpack.graph import build_import_graph
from ctxpack.ignore import IgnoreMatcher
from ctxpack.output import generate_markdown, write_output
from ctxpack.ranker import rank_files_simple, rank_files_smart, select_top_files
from ctxpack.scanner import FileInfo, filter_files, scan_directory
from ctxpack.watcher import FileWatcher

app = typer.Typer(
    name="ctxpack",
    help="Automatically gather project context for LLMs.",
    add_completion=False,
    no_args_is_help=True,
)
console = Console()


def version_callback(value: bool) -> None:
    """Print version and exit."""
    if value:
        console.print(f"ctxpack version {__version__}")
        raise typer.Exit()


@app.callback()
def main(
    version: Annotated[
        bool,
        typer.Option(
            "--version", "-v",
            help="Show version and exit.",
            callback=version_callback,
            is_eager=True,
        ),
    ] = False,
) -> None:
    """ctxpack - Automatically gather project context for LLMs."""
    pass


@app.command()
def init(
    path: Annotated[
        Path,
        typer.Argument(
            help="Directory to initialize (default: current directory)",
        ),
    ] = Path("."),
    force: Annotated[
        bool,
        typer.Option(
            "--force", "-f",
            help="Overwrite existing configuration",
        ),
    ] = False,
) -> None:
    """Initialize ctxpack in a project directory.
    
    Creates a .ctxpack/ folder with configuration and a .ctxpackignore file.
    """
    directory = path.resolve()
    
    if not directory.exists():
        console.print(f"[red]Error:[/red] Directory does not exist: {directory}")
        raise typer.Exit(1)
    
    if not directory.is_dir():
        console.print(f"[red]Error:[/red] Path is not a directory: {directory}")
        raise typer.Exit(1)
    
    success, message = init_ctxpack(directory, force=force)
    
    if success:
        console.print(Panel(
            f"[green]✓[/green] {message}\n\n"
            f"Created:\n"
            f"  • [cyan].ctxpack/config.toml[/cyan] - Configuration file\n"
            f"  • [cyan].ctxpackignore[/cyan] - Ignore patterns\n\n"
            f"Next steps:\n"
            f"  1. Review and edit [cyan].ctxpackignore[/cyan]\n"
            f"  2. Run [cyan]ctxpack pack[/cyan] to generate context",
            title="ctxpack initialized",
            border_style="green",
        ))
    else:
        console.print(f"[yellow]Warning:[/yellow] {message}")
        raise typer.Exit(1)


@app.command()
def pack(
    path: Annotated[
        Path,
        typer.Argument(
            help="Directory to pack (default: current directory)",
        ),
    ] = Path("."),
    max_files: Annotated[
        Optional[int],
        typer.Option(
            "--max-files", "-n",
            help="Maximum number of files to include",
        ),
    ] = None,
    max_bytes: Annotated[
        Optional[int],
        typer.Option(
            "--max-bytes", "-b",
            help="Maximum total output size in bytes",
        ),
    ] = None,
    extensions: Annotated[
        Optional[str],
        typer.Option(
            "--extensions", "-e",
            help="Comma-separated file extensions (e.g., .py,.js,.ts)",
        ),
    ] = None,
    include_tests: Annotated[
        bool,
        typer.Option(
            "--include-tests",
            help="Include test files",
        ),
    ] = False,
    exclude_tests: Annotated[
        bool,
        typer.Option(
            "--exclude-tests",
            help="Exclude test files (default)",
        ),
    ] = False,
    mode: Annotated[
        Optional[str],
        typer.Option(
            "--mode", "-m",
            help="Selection mode: simple or smart",
        ),
    ] = None,
    out: Annotated[
        Optional[Path],
        typer.Option(
            "--out", "-o",
            help="Output file (default: stdout)",
        ),
    ] = None,
    verbose: Annotated[
        bool,
        typer.Option(
            "--verbose", "-V",
            help="Show detailed scoring information",
        ),
    ] = False,
) -> None:
    """Generate a context package from the specified directory.
    
    Scans the project, ranks files by relevance, and outputs Markdown.
    """
    directory = path.resolve()
    
    if not directory.exists():
        console.print(f"[red]Error:[/red] Directory does not exist: {directory}")
        raise typer.Exit(1)
    
    # Load and merge config
    config = Config.load(directory)
    config = config.merge_cli_args(
        max_files=max_files,
        max_bytes=max_bytes,
        extensions=extensions,
        include_tests=include_tests,
        exclude_tests=exclude_tests,
        mode=mode,
    )
    
    # Load ignore patterns
    ignore_matcher = IgnoreMatcher.from_directory(directory)
    
    # Scan files
    with Progress(
        SpinnerColumn(),
        TextColumn("[progress.description]{task.description}"),
        console=console,
        transient=True,
    ) as progress:
        progress.add_task("Scanning files...", total=None)
        files = list(scan_directory(directory, config, ignore_matcher))
    
    if not files:
        console.print("[yellow]No matching files found.[/yellow]")
        raise typer.Exit(0)
    
    # Filter files
    filtered = filter_files(files, config)
    
    if not filtered:
        console.print("[yellow]No files remaining after filtering.[/yellow]")
        raise typer.Exit(0)
    
    # Rank files
    if config.mode == "smart":
        with Progress(
            SpinnerColumn(),
            TextColumn("[progress.description]{task.description}"),
            console=console,
            transient=True,
        ) as progress:
            progress.add_task("Building import graph...", total=None)
            graph = build_import_graph(filtered, directory)
        
        scored = rank_files_smart(filtered, config, graph)
    else:
        scored = rank_files_simple(filtered, config)
    
    # Select top files
    selected = select_top_files(scored, config.max_files, config.max_bytes)
    
    if not selected:
        console.print("[yellow]No files selected within size limits.[/yellow]")
        raise typer.Exit(0)
    
    # Generate output
    markdown = generate_markdown(
        directory,
        selected,
        len(files),
        config,
        verbose=verbose,
    )
    
    # Write output
    if out:
        write_output(markdown, out)
        console.print(
            f"[green]✓[/green] Context package written to [cyan]{out}[/cyan] "
            f"({len(selected)} files)"
        )
    else:
        write_output(markdown, None)


@app.command()
def watch(
    path: Annotated[
        Path,
        typer.Argument(
            help="Directory to watch (default: current directory)",
        ),
    ] = Path("."),
    out: Annotated[
        Path,
        typer.Option(
            "--out", "-o",
            help="Output file (required for watch mode)",
        ),
    ] = Path("ctxpack-output.md"),
    debounce: Annotated[
        Optional[float],
        typer.Option(
            "--debounce", "-d",
            help="Debounce delay in seconds",
        ),
    ] = None,
    max_files: Annotated[
        Optional[int],
        typer.Option(
            "--max-files", "-n",
            help="Maximum number of files",
        ),
    ] = None,
    max_bytes: Annotated[
        Optional[int],
        typer.Option(
            "--max-bytes", "-b",
            help="Maximum total size",
        ),
    ] = None,
    extensions: Annotated[
        Optional[str],
        typer.Option(
            "--extensions", "-e",
            help="Comma-separated extensions",
        ),
    ] = None,
    mode: Annotated[
        Optional[str],
        typer.Option(
            "--mode", "-m",
            help="Selection mode",
        ),
    ] = None,
    include_tests: Annotated[
        bool,
        typer.Option("--include-tests"),
    ] = False,
    exclude_tests: Annotated[
        bool,
        typer.Option("--exclude-tests"),
    ] = False,
) -> None:
    """Watch for file changes and auto-regenerate context package.
    
    Monitors the directory for changes and repacks automatically.
    """
    directory = path.resolve()
    
    if not directory.exists():
        console.print(f"[red]Error:[/red] Directory does not exist: {directory}")
        raise typer.Exit(1)
    
    # Load and merge config
    config = Config.load(directory)
    config = config.merge_cli_args(
        max_files=max_files,
        max_bytes=max_bytes,
        extensions=extensions,
        include_tests=include_tests,
        exclude_tests=exclude_tests,
        mode=mode,
        debounce=debounce,
    )
    
    # Load ignore patterns
    ignore_matcher = IgnoreMatcher.from_directory(directory)
    
    repack_count = 0
    
    def do_pack() -> None:
        """Run pack and write output."""
        nonlocal repack_count
        repack_count += 1
        
        files = list(scan_directory(directory, config, ignore_matcher))
        if not files:
            return
        
        filtered = filter_files(files, config)
        if not filtered:
            return
        
        if config.mode == "smart":
            graph = build_import_graph(filtered, directory)
            scored = rank_files_smart(filtered, config, graph)
        else:
            scored = rank_files_simple(filtered, config)
        
        selected = select_top_files(scored, config.max_files, config.max_bytes)
        if not selected:
            return
        
        markdown = generate_markdown(directory, selected, len(files), config)
        write_output(markdown, out)
        
        console.print(
            f"[dim][{repack_count}][/dim] "
            f"[green]✓[/green] Repacked {len(selected)} files to [cyan]{out}[/cyan]"
        )
    
    def on_change(changed: list[str]) -> None:
        """Handle file changes."""
        # Show what changed
        for path in changed[:3]:
            console.print(f"  [dim]Changed:[/dim] {Path(path).name}")
        if len(changed) > 3:
            console.print(f"  [dim]...and {len(changed) - 3} more[/dim]")
        
        do_pack()
    
    # Initial pack
    console.print(Panel(
        f"Watching [cyan]{directory}[/cyan]\n"
        f"Output: [cyan]{out}[/cyan]\n"
        f"Mode: [cyan]{config.mode}[/cyan]\n\n"
        f"Press [bold]Ctrl+C[/bold] to stop",
        title="ctxpack watch",
        border_style="blue",
    ))
    
    do_pack()
    
    # Start watching
    watcher = FileWatcher(directory, config, ignore_matcher, on_change)
    
    try:
        watcher.start()
        watcher.wait()
    except KeyboardInterrupt:
        pass
    finally:
        watcher.stop()
        console.print("\n[dim]Stopped watching.[/dim]")


if __name__ == "__main__":
    app()
```

---
