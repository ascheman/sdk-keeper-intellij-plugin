# Design note: Python interpreters

Status: proposal for 0.4.0, nothing implemented yet.

## Problem

JetBrains IDEs keep Python interpreters in the same SDK table as Java SDKs, and they never clean it up either.
On a Mac with Homebrew, every `brew upgrade` that moves `python@3.x` to a new patch release, or drops an old minor version, leaves entries behind that point to deleted folders.
Virtual environments built on such an interpreter break with it: their `bin/python` is a symlink to the base interpreter, and `pyvenv.cfg` names its folder.
The result looks like the Java case: dead entries, `Python 3.12 (2)`-style duplicates, and projects that suddenly have no working interpreter.

## Goal

The same promise as for Java, adapted to Python:

- One interpreter entry per managed minor version (`3.12`, `3.13`, ...), pointing to the newest installed patch release.
- Dead interpreters are reported, and removed only if the user opts in, as for Java.
- Broken virtual environments are reported with an offer to rebuild them; they are never changed silently.

Out of scope for the first version: conda, Poetry/Pipenv environments, remote, WSL and Docker interpreters, Windows.

## Sources

The first version reads interpreters from places that have a predictable layout:

| Source | Location | Version from |
|---|---|---|
| Homebrew | `$(brew --prefix)/opt/python@3.x/bin/python3.x` | formula name (minor), `Cellar/python@3.x/<patch>` (patch) |
| uv | `~/.local/share/uv/python/cpython-<version>-<platform>/` | folder name |
| pyenv | `~/.pyenv/versions/<version>/` | folder name |

python.org installers (`/Library/Frameworks/Python.framework/Versions/3.x`) can follow; their patch version needs the interpreter or its `Info.plist`.
Running the interpreter is the fallback, as the `release` file is for Java: in the background, with a timeout, and cached per path.

Homebrew offers a stable path per minor version (`opt/python@3.12`), as `~/.jdks-lts/21` does for Java.
Managed entries point there, so a patch upgrade does not break them; only removing a minor version does.

## Virtual environments

A venv cannot be pointed to another base interpreter; it has to be rebuilt.
The plugin therefore only detects and reports:

- A venv is broken when the `home` in its `pyvenv.cfg` no longer exists.
- The notification names the project and offers *Rebuild*: create the venv again with the newest interpreter of the same minor version (or the newest overall, if that minor is gone), then reinstall from the project's `requirements.txt` or `pyproject.toml`.
- Without a requirements file, the plugin only offers to open the interpreter settings.

Rebuilding runs `python -m venv` or `uv venv`, whichever created it (`pyvenv.cfg` says `uv = ...` for uv).

## Plugin structure

Today `plugin.xml` requires the Java plugin, so PyCharm, GoLand and WebStorm refuse to install SDK Keeper.
Before any Python code, the plugin is split:

- `plugin.xml` requires only the platform.
- The Java part moves to `sdk-keeper-java.xml`, loaded through an optional dependency on the Java plugin.
- The Python part goes into `sdk-keeper-python.xml`, loaded through an optional dependency on the Python plugin.
- `core` stays free of IDE classes, as now; the shared pieces (pruning rules, never-remove list, notifications, "Restore and keep") move out of the Java-specific code.

Each part has its own settings section and its own sync, so a problem in one cannot block the other.
The refactoring ships on its own (0.4.0 without Python features would be fine) and must not change anything for Java users.

## Settings

A section *Python Interpreters*, off by default for the first release:

- Managed versions (empty: all minor versions that are installed and not end-of-life).
- Source preference, like the vendor preference for Java: `brew,uv,pyenv`.
- Remove dead interpreters (experimental, off by default).
- Check virtual environments on project open (on).

## Testing

- `core`: parsing of the folder layouts and `pyvenv.cfg`, and the selection of the newest patch, as plain unit tests.
- IDE: platform tests with fake interpreter folders, as the Java tests use fake JDKs.
- A contract test against real Homebrew and uv layouts, like the SDKMAN contract test, run weekly on macOS.
- Marketplace screenshots in PyCharm, once the feature is visible.

## Open questions

- Which plugin and module IDs to depend on: the Python plugin was split into a core and a Pro part (`PythonCore`, `Pythonid`); the dependency must work in PyCharm and in IntelliJ IDEA with the Python plugin.
- How interpreter entries are named today in each IDE, and whether renaming them to `3.12` breaks anything that refers to them by name (run configurations do).
- Whether the IDE's own Python APIs offer what is needed for creating interpreter entries without internal APIs.
- End-of-life data: python.org publishes it, endoflife.date has an API; or simply manage what is installed.
- Whether rebuilding a venv belongs in this plugin at all, or whether reporting it is enough.
