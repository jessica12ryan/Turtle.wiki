[English](Security) | **Français** | [Español](Security-ES)

# Sécurité

## Signaler une vulnérabilité

Ne pas ouvrir d'issue publique. Contacter le mainteneur ou utiliser l'onglet GitHub Security Advisory.

## Contrôles intégrés

- Cookies de session `HttpOnly`, `SameSite=Lax`, `Secure` en HTTPS ; timeout inactivité 1h.
- CSRF via `verify_csrf()`.
- Middleware auth/rôle/permission + contrôles de ressource `App\Core\Access`.
- Requêtes SQL paramétrées, échappement `h()`, validation extension+MIME des uploads.
- En-têtes de sécurité : X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy, HSTS en HTTPS, CSP avec nonce.
- Fetch sortants (NTP/mises à jour) limités aux endpoints HTTPS publics ; refus de HTTP, credentials intégrés, adresses privées/loopback/link-local.
- Mailpit lié à loopback par défaut ; ne jamais exposer sur `0.0.0.0`.
- Restauration setup non authentifiée uniquement sur installation neuve sans comptes actifs.

## Recommandations

Utiliser HTTPS, mots de passe forts, restreindre l'exposition réseau, mettre à jour les images/dépendances, sauvegarder DB + stockage.