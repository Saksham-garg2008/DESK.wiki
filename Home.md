# DESK

DESK is a lightweight, cross-platform AI desktop assistant built with Python and PySide6.

It combines AI-powered conversations with persistent memory, a local workspace, browser capabilities, and controlled desktop actions.

DESK is designed around a simple principle:

> **The AI decides what it wants to do. DESK decides how that action is executed.**

## Core Features

- **AI Agents** — Separate agents can be configured for different tasks and conversations.
- **Persistent Memory** — Important information can persist between conversations.
- **Workspace** — DESK can work with locally stored artifacts and files.
- **Browser Actions** — Agents can open and interact with browser-related actions.
- **Application Actions** — DESK can discover applications available on the operating system and launch them.
- **Controlled Agentic Actions** — Actions are represented through a structured protocol rather than allowing the model to directly execute arbitrary system commands.
- **Cross-Platform Design** — DESK is designed to work across Windows, Linux, and macOS.

## Technology

DESK is primarily built using:

- Python
- PySide6
- GitHub Actions
- PyInstaller

The application intentionally keeps its dependency footprint small.

## Documentation

Use the pages in the sidebar to learn about individual parts of DESK:

- **Architecture** — How the application is organized.
- **Agents & Memory** — How agents and persistent memory work.
- **Agentic Actions** — How structured actions are generated and executed.
- **Browser Actions** — Browser-related functionality.
- **Application Actions** — Application discovery and launching.
- **Data & Persistence** — Where DESK stores user data.
- **Configuration** — Application configuration and settings.
- **Building from Source** — Building and packaging DESK.
- **Contributing** — Guidelines for working on the project.
- **Filesystem Discovery & Search** - How DESK searches files
