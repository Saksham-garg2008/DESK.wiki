# Architecture

DESK is organized into separate components so that the user interface, AI inference, memory, workspace, and desktop actions remain independent.

## High-Level Structure

```text
DESK
│
├── UI
│   ├── Main Window
│   └── Chat Panel
│
├── Core
│   ├── Inference
│   ├── Memory
│   ├── History
│   ├── Workspace / Artifacts
│   ├── Configuration
│   └── Agent Actions
│
├── Configuration
│
├── Workspace
│
└── Bucket
```

## Main Components

### `main.py`

The application's entry point.

It initializes DESK and starts the PySide6 application.

### `core/inference_manager.py`

Responsible for communication between DESK and the configured AI provider.

It handles the inference side of the application and works with the structured action system when an agent requests an action.

### `core/compute_manager.py`

Handles computational operations used by DESK.

Keeping computation separate from inference allows the application to perform local processing without placing everything inside the AI layer.

### `core/memory_manager.py`

Responsible for persistent memory.

Memory is kept separately from the conversation interface so that information can remain available across sessions.

### `core/history_manager.py`

Handles conversation history and persistence of previous chats.

### `core/artifact_manager.py`

Manages artifacts created or stored through DESK's workspace.

### `core/config_loader.py`

Loads and manages application configuration.

This allows settings to remain separate from the application code.

### `core/agent_protocol.py`

Defines the structured protocol used when an AI agent requests a desktop action.

This provides a controlled boundary between AI-generated instructions and actual system operations.

### `core/agent_actions.py`

Handles the execution of supported agent actions.

The action layer is responsible for interpreting validated requests and carrying out the corresponding operation.

### `core/applications.py`

Handles application discovery and application launching.

DESK does not need to maintain a manually hardcoded list of every application installed on a user's computer.

### `core/chrome_profiles.py`

Handles Chrome profile configuration used by browser-related actions.

## UI

The interface is primarily implemented using PySide6.

Important UI components include:

- `ui/main_window.py`
- `ui/chat_panel.py`

The UI communicates with the core systems rather than directly implementing AI or operating-system logic.

## Design Principle

DESK keeps the AI layer and execution layer separate.

The model can express an intended action, but the application remains responsible for deciding whether and how that action is executed.

This separation makes the system easier to control, debug, and extend.