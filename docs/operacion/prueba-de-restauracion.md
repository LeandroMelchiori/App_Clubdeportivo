# Prueba de restauración

Registro de la prueba real de backup y restauración de la base de producción.

- **Fecha:** 2026-11-26
- **Entorno:** producción, `https://api-club.sachadev.me`, en la VM de la plataforma Docker de OCI
- **Versión de la API:** `v0.4.0`

## Qué se probó

Probé el circuito completo, con las mismas piezas que usa el backup diario:

1. `pg_dump` dentro del contenedor de PostgreSQL.
2. Subida a Object Storage con Instance Principal, sin credenciales en la VM.
3. Descarga desde el bucket.
4. Restauración en una base aparte, `clubdeportivo_restauracion`, sin tocar la de producción.

La base de producción no tenía datos, así que antes cargué datos sintéticos por la API pública:

- un club, con una administradora y una persona del personal, ambas con emails `@example.com`;
- los dos ingresos, que generan sesiones y tokens de renovación;
- una renovación de sesión, que deja un token usado.

## Pasos

```bash
sudo systemctl start club-deportivo-backup.service
sudo journalctl -u club-deportivo-backup -n 5
sudo /usr/local/sbin/club-deportivo-restaurar
```

Después borré la base de restauración con `dropdb` y, en una sola transacción, los datos sintéticos de producción.

## Resultado

- **Backup:** `postgres/clubdeportivo-20261126T152755Z.dump`, 19.757 bytes, en 3 segundos.
- **Restauración:** 4 segundos, incluida la descarga desde el bucket. `pg_restore` terminó sin errores.

| Tabla | Producción | Restaurada |
|---|---:|---:|
| `club_memberships` | 2 | 2 |
| `clubs` | 1 | 1 |
| `flyway_schema_history` | 3 | 3 |
| `refresh_tokens` | 3 | 3 |
| `sessions` | 2 | 2 |
| `users` | 2 | 2 |

En la base restaurada estaban también las 5 reglas por fila y las migraciones 1, 2 y 3 de Flyway.

Después de la limpieza, producción volvió a quedar sin datos, con solo el historial de Flyway, y la API siguió respondiendo 200 en `/api/v1/health`. El backup de prueba sigue en el bucket hasta que la regla de ciclo de vida lo borre, a los 30 días. La VM no tiene permiso para borrarlo.

## Lo que se corrigió

La prueba mostró que `sudo` en la VM no busca en `/usr/local/sbin`, porque su `secure_path` no lo incluye. Los scripts se llaman con la ruta completa, y el README quedó así.
