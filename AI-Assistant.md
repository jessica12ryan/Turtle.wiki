**English** | [Français](AI-Assistant-FR) | [Español](AI-Assistant-ES)

# AI Assistant

Turtle includes an optional AI Assistant for natural-language queries about properties, tenants, tickets, and other supported data.

## Availability and Access

- The assistant is **admin-enabled** per installation.
- Tenants never have access.
- Access is controlled by the `ai_assistant.access` permission and admin settings.

## Providers

Supported providers in the codebase include:

| Provider | Notes |
|---|---|
| OpenAI | OpenAI-compatible API |
| OpenRouter | OpenAI-compatible API |
| OpenCode | OpenCode Zen gateway, OpenAI-compatible format |
| OpenCode Server | Self-hosted HttpApi, e.g. `http://192.168.2.4:4096`; uses HTTP Basic auth with username `opencode` and configured password (fallback behavior on 401) |
| Claude | Anthropic API format |
| Gemini | Google Generative Language API format |

Each provider keeps its own API key/configuration. The model list can be refreshed from the provider before saving.

## Configuration

Configure in **Settings → AI Assistant**:

- Enable/disable assistant
- Select provider
- Set model
- Set provider API key/password/base URL as applicable
- Refresh available models

Relevant settings keys include `ai_assistant_enabled`, `ai_provider`, `ai_model`, and provider-specific key/base URL settings.

## Privacy and Safety

- Property and tenant identifiers are pseudonymized before data leaves the installation.
- Responses may be inaccurate; verify important information before taking action.
- AI provider calls are made server-side, so Docker and Home Assistant ingress behave consistently.

## Conversations

The assistant supports conversation-style routes: create conversation, get conversation, chat, rename, and delete. This allows ongoing assistant sessions in the UI.