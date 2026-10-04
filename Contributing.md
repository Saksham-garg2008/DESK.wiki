# Contributing

DESK is an open-source project and contributions are welcome.

## Before Making Changes

Understand the part of the application you are modifying.

For larger changes, identify whether the functionality belongs in:

- UI
- Inference
- Memory
- Workspace
- Configuration
- Agent protocol
- Action handlers
- Operating-system integration

Avoid putting core functionality directly inside UI components when it can live in the appropriate core module.

## Keep Changes Focused

Prefer small, focused changes over large rewrites.

A focused change is easier to:

- Test
- Review
- Debug
- Revert
- Understand later

## Cross-Platform Considerations

DESK is intended to run across Windows, Linux, and macOS.

When adding an operating-system-specific feature, keep the platform-specific implementation isolated wherever possible.

Do not assume that a path, executable, command, or application location is identical across operating systems.

## Testing

Before submitting a change:

1. Run DESK locally.
2. Test the affected functionality.
3. Check that existing functionality still works.
4. Consider how the change behaves on other supported operating systems.
5. Check that user data and existing configuration are not unintentionally affected.

## Pull Requests

A pull request should explain:

- What changed
- Why it changed
- How it was tested
- Any platform-specific considerations

Keep pull requests focused on the change being introduced.