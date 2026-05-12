# Arquitectura

Galería Viva está organizado en **cuatro capas** que viven en cuatro carpetas del monorepo: el **frontend** que se sirve desde Cloudflare Pages, el **backend** que corre como Cloudflare Worker, la **infraestructura** declarada en Terraform y un **tooling** en Docker para validar contenido. El catálogo de obras se versiona en el repo (`frontend/assets/data/artworks.json`) y se persiste también en D1 a través del Worker.

## Diagrama de flujo

```text
┌──────────────────────────┐         ┌──────────────────────────┐
│   Navegador del cliente  │         │     Navegador artista    │
│  /customer · /gallery    │         │         /artist          │
└────────────┬─────────────┘         └────────────┬─────────────┘
             │                                    │
             │              React + Vite          │
             │           Cloudflare Pages         │
             ▼                                    ▼
   ┌──────────────────────────────────────────────────────┐
   │   paaginaludos.pages.dev (frontend estático + SPA)   │
   │                                                      │
   │   Pages Functions:                                   │
   │     POST /api/login    → autenticación demo         │
   │     POST /api/monitor  → forward a Axiom (frontend)  │
   └────────────┬──────────────────────────┬──────────────┘
                │                          │
                │ fetch(/artworks)         │ ingest event
                │ fetch(/login)            │
                ▼                          ▼
   ┌──────────────────────────┐   ┌──────────────────────┐
   │  art-worker (Worker JS)  │   │   Axiom (frontend)   │
   │                          │   │  dataset configurado │
   │  GET  /health            │   └──────────────────────┘
   │  GET  /artworks          │
   │  PUT  /artworks          │
   │  POST /artworks          │
   │  POST /login             │
   │  POST /monitor           │──────────────►  ┌──────────────────────┐
   └────────────┬─────────────┘  ingest event   │   Axiom (backend)    │
                │                                │  dataset configurado │
                │ binding DB                     └──────────────────────┘
                ▼
   ┌──────────────────────────┐
   │   Cloudflare D1 (SQL)    │
   │   art-db                 │
   │                          │
   │   artworks (catálogo)    │
   │   login_events (auditoría)│
   └──────────────────────────┘
```

## Componentes

### Frontend (`frontend/`)

Aplicación React 19 con Vite 6 y TypeScript. Tres rutas principales (`/customer`, `/gallery`, `/artist`) servidas como SPA gracias al fallback `public/_redirects` que Cloudflare Pages aplica.

El frontend habla con el Worker (`art-worker`) para:
- Leer el catálogo (`GET /artworks`)
- Persistir cambios del artista (`PUT/POST /artworks`)
- Reportar eventos al endpoint `POST /monitor`

También llama a Pages Functions (`/api/login`, `/api/monitor`) que viven en el mismo dominio del frontend.

### Backend (`backend/`)

Worker llamado **`art-worker`** (`art-worker-dev` en dev), entrypoint `src/worker.js`. Expone seis endpoints (ver [API Reference](API-Reference)) y se conecta a D1 mediante el binding `DB` declarado en `wrangler.toml`.

El Worker también envía eventos a Axiom usando `backend/src/axiom.js`:

- Cada request HTTP genera un evento `http_request` con duración, status, path y geo (`colo`, `country`).
- Logins exitosos y fallidos generan `login_success` / `login_failed`.
- Errores no controlados generan `unhandled_error`.
- El endpoint `/monitor` recibe eventos del frontend y los reenvía a Axiom.

### Pages Functions (`frontend/functions/api/`)

Dos endpoints servidos desde Cloudflare Pages en el mismo dominio del frontend:

- **`login.js`** — autenticación demo equivalente al `/login` del Worker. Permite que el frontend funcione sin depender del Worker para el login inicial.
- **`monitor.js`** — recibe eventos del frontend y los reenvía al ingest URL de Axiom configurado en las variables de Pages.

### Infraestructura (`infra/`)

Terraform con el provider de Cloudflare 4.x administra tres recursos:

- **Cloudflare Pages Project** (`paaginaludos-devops`) — módulo `infra/pages/`
- **Cloudflare D1 Database** (`art-db`, creación condicional con `create_d1_database`) — módulo `infra/db/`
- **Cloudflare Worker Script** (`art-worker`) — módulo `infra/workers/`

El módulo del Worker está configurado con `ignore_changes = [content]` para que Terraform sólo administre bindings e infraestructura: el código del Worker lo despliega Wrangler desde el pipeline de CI/CD.

### Tooling Docker (`docker/`)

Imagen `galeria-viva-tooling` basada en `node:20-alpine` con usuario sin privilegios. Su único propósito es ejecutar `validate-manifest.mjs` para verificar `artworks.json` desde un entorno reproducible (CI o local). Se publica a Docker Hub desde el workflow `docker.yml`.

## Flujo editorial

```text
[Edita artworks.json o usa /artist] 
        │
        ▼
[Commit a feature/* o content/*]
        │
        ▼
[Pull Request a develop]
        │
        ├── CI dispara: validate-manifest, tests, type-check, build
        ├── frontend-deploy-dev dispara: preview en Pages
        └── backend-deploy-dev dispara: art-worker-dev
        │
        ▼
[Merge a main]
        │
        ├── CI corre completo
        ├── backend-deploy-prod despliega art-worker
        └── Pages re-buildea y publica producción
        │
        ▼
[smoke.yml corre cada día a las 12:00 UTC contra producción]
```

## Decisiones clave

**Por qué Cloudflare Pages en lugar de Vercel/Netlify**: la propuesta original pedía edge computing y el ecosistema completo (Pages + Workers + D1) vive en el mismo proveedor. Esto simplifica los bindings y reduce latencia entre frontend y API.

**Por qué un Worker separado además de Pages Functions**: las Pages Functions son útiles para endpoints "ligeros" servidos desde el mismo dominio del frontend (login y monitor), pero un Worker independiente (`art-worker`) permite separar el ciclo de vida del API, sus secrets y su pipeline de deploy del frontend.

**Por qué Terraform si ya hay Wrangler**: Terraform administra los recursos *de infraestructura* (proyecto Pages, D1, configuración del Worker, bindings, variables). El código del Worker lo despliega Wrangler. Esta separación evita conflictos entre IaC y CI/CD.

**Por qué Axiom en lugar de Sentry o Datadog**: Axiom es liviano, gratis hasta cierto volumen, y maneja eventos JSON estructurados de forma natural. Se conecta a Workers y a Pages Functions con dos POSTs y nada más.

**Por qué imagen Docker si todo es serverless**: la propuesta del proyecto pedía explícitamente una imagen publicada en Docker Hub. La aprovechamos para validación reproducible de contenido (`validate-manifest`) que cualquier colaborador puede correr sin instalar Node localmente.
