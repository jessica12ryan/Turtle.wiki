[English](AI-Assistant) | **Français** | [Español](AI-Assistant-ES)

# Assistant IA

Assistant IA optionnel pour requêtes en langage naturel sur propriétés, locataires, tickets, etc.

## Disponibilité

- Activé par l'admin par installation.
- Les locataires n'y ont jamais accès.
- Contrôlé par `ai_assistant.access` et les paramètres admin.

## Fournisseurs

OpenAI, OpenRouter, OpenCode (Zen gateway), OpenCode Server (HttpApi auto-hébergé, Basic Auth `opencode` + mot de passe configuré), Claude (Anthropic), Gemini (Google).

Chaque fournisseur conserve sa propre clé/configuration. La liste des modèles peut être rafraîchie avant sauvegarde.

## Confidentialité

- Les identifiants de propriétés/locataires sont pseudonymisés avant sortie de l'installation.
- Les réponses peuvent être inexactes ; vérifier avant action.
- Les appels fournisseurs sont faits côté serveur.