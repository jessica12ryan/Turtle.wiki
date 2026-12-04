[English](AI-Assistant) | [Français](AI-Assistant-FR) | **Español**

# Asistente de IA

Asistente opcional para consultas en lenguaje natural sobre propiedades, inquilinos, tickets, etc.

## Disponibilidad

- Habilitado por admin por instalación.
- Los inquilinos nunca tienen acceso.
- Controlado por `ai_assistant.access` y configuración admin.

## Proveedores

OpenAI, OpenRouter, OpenCode (Zen gateway), OpenCode Server (HttpApi autoalojado, Basic Auth `opencode` + contraseña configurada), Claude (Anthropic), Gemini (Google).

Cada proveedor mantiene su propia clave/configuración. La lista de modelos puede actualizarse antes de guardar.

## Privacidad

- Los identificadores de propiedades/inquilinos se pseudonimizan antes de salir de la instalación.
- Las respuestas pueden ser inexactas; verificar antes de actuar.
- Las llamadas a proveedores se hacen del lado del servidor.