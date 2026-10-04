# Browser Actions

DESK can perform browser-related actions through its controlled action system.

## Opening Websites

An agent can request that DESK open a website.

For example, the agent may determine that a request requires opening YouTube and return an appropriate browser action.

DESK then handles the actual browser launch.

## Searching

Browser actions can also be used when a user asks DESK to search for something online.

The AI determines the user's intent while DESK handles the browser operation.

## Chrome Profiles

DESK supports configurable Chrome profiles.

A Chrome profile can be assigned through DESK's settings rather than requiring the AI model to decide which local profile should be used.

This keeps user-specific configuration outside the model's decision-making process.

## Separation of Responsibilities

The browser system follows the same principle as the rest of DESK:

```text
AI
 │
 │ determines intent
 ▼
DESK
 │
 │ applies configured browser settings
 ▼
Chrome
```

The AI does not need to know the user's local Chrome profile directory.