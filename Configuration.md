# Configuration

DESK keeps configurable application settings separate from its core application logic.

Configuration is handled through the application's configuration system and exposed through the user interface where appropriate.

## Examples of Configurable Settings

Depending on the current version of DESK, configuration can include:

- AI provider settings
- Agent configuration
- Browser settings
- Chrome profile selection
- Other application preferences

## Chrome Profiles

Chrome profile selection is configured by the user.

This allows DESK to use the intended Chrome profile without requiring the AI model to select a local profile.

## AI Providers

DESK's inference layer is separated from the rest of the application.

This allows provider-specific communication to remain inside the inference system rather than being spread throughout the UI and action layers.

## Configuration Principle

Configuration should describe **how the user's DESK environment should behave**.

It should not require the AI model to know machine-specific implementation details such as executable paths or local directories.