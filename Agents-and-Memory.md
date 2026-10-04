# Agents & Memory

DESK is built around AI agents that can maintain their own conversations and use the capabilities provided by the application.

## Agents

An agent represents a configured AI assistant inside DESK.

Different agents can be used for different purposes while sharing the same underlying application infrastructure.

An agent can have access to capabilities such as:

- Conversation
- Memory
- Workspace functionality
- Browser actions
- Desktop actions

Capabilities are controlled by DESK rather than being left entirely to the AI model.

## Memory

DESK provides persistent memory so that selected information can remain available after a conversation ends.

Memory is stored locally on the user's machine.

This means DESK does not need to recreate all context from previous conversations every time the application starts.

## Conversation History vs Memory

These are separate concepts.

### Conversation History

Conversation history represents previous chats and messages.

It allows users to return to previous conversations.

### Memory

Memory represents information that DESK can retain independently of a specific conversation.

For example, a useful preference or piece of context can remain available when a new conversation begins.

## Local Storage

DESK stores its application data outside the application executable.

This is particularly important for packaged builds because executable files may be replaced during updates.

Keeping user data separate means application updates do not need to overwrite the user's existing data.