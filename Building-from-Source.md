# Building from Source

DESK is a Python application using PySide6.

## Requirements

The basic development environment requires:

- Python
- PySide6
- Git

The exact Python version should follow the version currently supported by the project.

## Clone the Repository

Clone the repository and enter the project directory:

```bash
git clone <repository-url>
cd DESK
```

## Create a Virtual Environment

On Linux/macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

On Windows:

```powershell
python -m venv .venv
.venv\Scripts\activate
```

## Install Dependencies

```bash
pip install -r requirements.txt
```

## Run DESK

```bash
python main.py
```

## Packaging

DESK uses PyInstaller for packaged application builds.

The project also uses GitHub Actions to build release artifacts for supported platforms.

Packaged builds allow users to run DESK without manually creating the Python development environment.

## Development Principle

When modifying DESK, changes should remain as isolated as practical.

For example:

```text
UI
 │
 ▼
Core Logic
 │
 ├── Inference
 ├── Memory
 ├── Actions
 └── Workspace
```

This helps prevent operating-system-specific or UI-specific code from spreading throughout the project.