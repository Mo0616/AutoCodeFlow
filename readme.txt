AutoCodeFlow - Guia de despliegue local
======================================

1. Requisitos previos
   - Docker Desktop (o Docker Engine) 24.x o superior y Docker Compose v2.
   - Puertos 5678 (n8n) y 5433 (PostgreSQL) libres en el host.

2. Variables de entorno
   - `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`: credenciales que usara la base de datos y n8n.
   - `N8N_USER`, `N8N_PASSWORD`: credenciales iniciales del panel de n8n.
   - `N8N_HOST`, `N8N_PROTOCOL`, `WEBHOOK_URL`, `GENERIC_TIMEZONE`, `TZ`: ajusta URLs y zona horaria.

3. Puesta en marcha
   1. Abre una terminal en la raiz del proyecto: `c:\Users\User\Documents\semestre 8\arquitectura_software\AutoCodeFlow`.
   2. Ejecuta `docker compose pull` para asegurarte de tener las imagenes mas recientes (opcional).
   3. Levanta los servicios en segundo plano:
      ```
      docker compose up -d
      ```
   5. Verifica que ambos contenedores esten sanos:
      ```
      docker compose ps
      ```
      El servicio `db` debe mostrar estado `healthy` y `n8n` como `running`.
   6. Accede a n8n desde tu navegador en `http://localhost:5678/` usando las credenciales definidas.

4. Mantenimiento y datos
   - Los datos persistentes se guardan en los volumenes `n8n_data` y `postgres_data`.
   - Para detener todo: `docker compose down`. Conserva los volumenes a menos que anadas `-v`.
   - Para ver logs en vivo: `docker compose logs -f n8n` o `docker compose logs -f db`.
   - Actualiza n8n/postgres con `docker compose pull` seguido de `docker compose up -d`.

5. Solucion de problemas rapida
   - Healthcheck fallido en `db`: revisa los valores de `POSTGRES_*` y que el puerto 5433 no este ocupado.
   - n8n no conecta a la base: confirma que `DB_POSTGRESDB_*` en `docker-compose.yml` apunta al contenedor `db`.
   - Cambios en `.env` no se aplican: vuelve a ejecutar `docker compose up -d` tras modificar el archivo.
