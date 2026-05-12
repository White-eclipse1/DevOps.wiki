# CI/CD Pipeline

Galería Viva tiene **siete workflows** de GitHub Actions en `.github/workflows/`, cada uno con un rol específico. La filosofía es: separar validación (CI) de despliegue (CD), y separar backend de frontend para que cambios en una capa no disparen pipelines innecesarios en la otra.

## Mapa de workflows

```text
┌──────────────────────────────────────────────────────────────────┐
│                        Trigger del workflow                       │
├──────────────────────────┬───────────────────────────────────────┤
│  Push a develop          │  ci.yml, frontend-deploy-dev.yml      │
│                          │  backend-ci.yml, backend-deploy-dev.yml│
├──────────────────────────┼───────────────────────────────────────┤
│  Push a main             │  ci.yml, backend-deploy-prod.yml,     │
│                          │  docker.yml                            │
├──────────────────────────┼───────────────────────────────────────┤
│  PR a develop/main       │  ci.yml, backend-ci.yml               │
├──────────────────────────┼───────────────────────────────────────┤
│  Cron diario 12:00 UTC   │  smoke.yml                            │
├──────────────────────────┼───────────────────────────────────────┤
│  Manual (workflow_dispatch)│ smoke.yml                          │
└──────────────────────────┴───────────────────────────────────────┘
```

## `ci.yml` — Integración continua general

**Trigger**: push y PR a `main` y `develop`.

**Qué hace**:
1. Checkout del repo
2. Setup de Node 20
3. `npm install` en `frontend/`
4. **Validate manifest**: corre `node scripts/validate-manifest.mjs` para verificar que `artworks.json` está bien formado, sin IDs duplicados, con imágenes existentes y años en rango.
5. **Type-check**: `tsc -b` sin emitir.
6. **Tests**: `vitest run` sobre `src/__tests__/`.
7. **Build**: `npm run build` para garantizar que `dist/` se genera correctamente.
8. **Upload artifact**: sube `dist-${{ github.sha }}` con retención de 7 días.

**Concurrency**: cancela runs anteriores del mismo branch para no acumular jobs viejos.

## `backend-ci.yml` — CI del Worker

**Trigger**: push y PR sobre cambios en `backend/**`.

**Qué hace**:
1. Setup de Node 20
2. `npm install` en `backend/`
3. **Tests**: `vitest run` (12 tests: health, login, monitor, CORS, 404)
4. **Dry-run del bundle**: `wrangler deploy --env dev --dry-run` para validar que el bundle compila contra la configuración del Worker, sin desplegar nada.

Este workflow corre antes de cualquier deploy y bloquea merges si los tests fallan.

## `backend-deploy-dev.yml` — Deploy del Worker a dev

**Trigger**: push a `develop` con cambios en `backend/**`.

**Qué hace**:
1. Reusa el job de tests de `backend-ci`.
2. Si pasa, ejecuta `wrangler deploy --env dev` con el `CLOUDFLARE_API_TOKEN` del repo.
3. Aplica migraciones pendientes de D1 contra `art-db-dev`:
   ```bash
   npx wrangler d1 migrations apply art-db-dev --env dev --remote
   ```
4. Inyecta los secrets de Axiom (`AXIOM_TOKEN_BACKEND`, `AXIOM_INGEST_URL_BACKEND`) usando `wrangler secret put` con valores tomados de los GitHub Secrets.

**Resultado**: la URL `art-worker-dev.<subdomain>.workers.dev` queda actualizada.

## `backend-deploy-prod.yml` — Deploy del Worker a producción

**Trigger**: push a `main` con cambios en `backend/**`.

**Qué hace**:
1. **Gate de tests obligatorio**: los 12 tests deben pasar.
2. `wrangler deploy --env production` contra `art-worker`.
3. Aplica migraciones pendientes contra `art-db`:
   ```bash
   npx wrangler d1 migrations apply art-db --env production --remote
   ```
4. Inyecta los secrets de Axiom para producción.

**Resultado**: `https://art-worker.agentemafigue.workers.dev` apunta a la versión nueva.

## `frontend-deploy-dev.yml` — Validación del frontend en dev

**Trigger**: push a `develop` con cambios en `frontend/**`.

**Qué hace**:
1. Validate manifest
2. Tests del frontend con Vitest
3. `npm run build` para verificar que el frontend compila
4. Sube `dist-${{ github.sha }}` como artifact

Cloudflare Pages se entera por su integración nativa con GitHub y crea su propio deploy de preview a `<branch>-<hash>.paaginaludos-devops.pages.dev`. Este workflow es complementario y se asegura de que **antes** de que Pages buildee, ya sabemos que el código compila y los tests pasan.


Si cualquiera falla, el workflow falla y queda visible en la pestaña Actions. El siguiente paso (pendiente en el backlog, tarea C-13) es agregar notificación a Slack o email.

**Variable de entorno**:

## `docker.yml` — Build y push de la imagen tooling

**Trigger**: push a `main` con cambios en `docker/Dockerfile`, `frontend/scripts/**` o `frontend/assets/data/**`.

**Qué hace**:
1. Login a Docker Hub usando `DOCKERHUB_USERNAME` y `DOCKERHUB_TOKEN`.
2. `docker build -t galeria-viva-tooling -f docker/Dockerfile .`
3. Etiqueta con `latest` y con `sha-<commit-corto>`.
4. Push de ambos tags a Docker Hub.

**Guard**: si `SKIP_DOCKER == 'true'` (variable del repo), el job no corre. Esto permite a forks externos no romper el pipeline sin tener acceso a los secrets de Docker Hub.

## Concurrencia y orden

Los workflows usan `concurrency` groups para evitar acumular runs duplicados:

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

Esto significa que si pusheas dos commits seguidos a `develop`, el run del primer commit se cancela y solo termina el del segundo.

## Secrets necesarios en el repo

En `Settings > Secrets and variables > Actions`:

| Secret                       | Lo usa                                  |
|------------------------------|-----------------------------------------|
| `CLOUDFLARE_API_TOKEN`       | Wrangler (deploys de Worker)             |
| `CLOUDFLARE_ACCOUNT_ID`      | Wrangler                                |
| `AXIOM_TOKEN_BACKEND`        | Inyectado al Worker en cada deploy       |
| `AXIOM_INGEST_URL_BACKEND`   | Inyectado al Worker en cada deploy       |
| `DOCKERHUB_USERNAME`         | Login para `docker.yml`                  |
| `DOCKERHUB_TOKEN`            | Login para `docker.yml`                  |

Y como **variable** (no secret):

| Variable        | Lo usa                                |
|-----------------|---------------------------------------|
| `SMOKE_BASE_URL`| `smoke.yml`                           |
| `SKIP_DOCKER`   | `docker.yml` para deshabilitar en forks|

## Cómo correr un workflow manualmente

Cualquier workflow con `workflow_dispatch` (actualmente solo `smoke.yml`) se puede correr desde la pestaña Actions:

1. Abre el repo en GitHub
2. **Actions** > selecciona "Smoke Tests" (o el workflow que quieras)
3. **Run workflow** > pick branch > **Run workflow**

## Cómo agregar un workflow nuevo

Coloca el archivo `.yml` en `.github/workflows/` y comitéalo. GitHub lo detecta automáticamente. Tres reglas de oro:

1. **Concurrency**: agrégalo siempre para evitar runs apilados.
2. **Permisos mínimos**: declara `permissions:` explícitamente; default es restrictivo y eso es bueno.
3. **Paths filter**: usa `paths:` para que el workflow solo corra cuando los archivos relevantes cambien — evita disparar pipelines de backend por cambios solo de CSS.
