[English](Backup-Restore-and-Updates) | [Français](Backup-Restore-and-Updates-FR) | **Español**

# Copia de seguridad, restauración y actualizaciones

## Copias de seguridad

Respaldo completo en formato `.turtle` desde **Configuración → Copia de seguridad y restauración**. Incluya base MySQL y almacenamiento subido (`mysql-data`, `turtle-storage`).

## Restauración

- **Primer inicio**: `/setup/restore` solo en instalación nueva sin cuentas activas.
- **Después de instalar**: usar **Configuración → Copia de seguridad y restauración** autenticado.

## Actualizaciones

- **En la app (admin)**: Configuración → Actualizaciones → Verificar/Aplicar.
- **Manual**:

```bash
git checkout stable && git pull && docker compose up -d --build
```

- **`update.sh`**: respaldo temporal, fetch, pull fast-forward, migraciones, rebuild Docker, restaura en caso de fallo.

Comprobaciones opcionales de supply chain: `UPDATE_EXPECTED_REMOTE`, `UPDATE_EXPECTED_SHA`, `UPDATE_VERIFY_SIGNATURES=1`.

## Migraciones

`database/migrate.sh` es idempotente. Una migración fallida debe abortar inicio/actualización. Haga respaldo antes de actualizaciones mayores.