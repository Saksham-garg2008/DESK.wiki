# Application Actions

DESK can discover and launch applications installed on the user's computer.

## Dynamic Application Discovery

DESK does not depend on a manually maintained list of application names and executable paths.

Instead, application discovery uses the operating system's available application information.

This allows the same feature to work with applications that were installed after DESK was installed.

## Operating Systems

Application discovery is designed around the conventions of each operating system.

### Linux

Linux application information can be discovered through desktop application entries.

### Windows

Windows application discovery can use applications exposed through the Start Menu and system application mechanisms.

### macOS

macOS application launching uses the operating system's application mechanisms.

## Example

A user can ask:

```text
Open the calculator.
```

The agent determines that the required action is to open an application:

```text
open_application("calculator")
```

DESK then searches the available applications and launches the appropriate match.

The model does not need to know whether the application is located at:

```text
/usr/bin/...
```

or:

```text
C:\Program Files\...
```

or inside:

```text
/Applications/...
```

## Why This Matters

Keeping operating-system-specific details inside DESK means the AI can reason at a higher level.

The agent requests:

```text
Open Calculator
```

rather than:

```text
Execute this exact file path
```

This makes the action system more portable and easier to maintain.