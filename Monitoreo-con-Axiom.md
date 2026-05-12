# Monitoreo con Axiom

Galería Viva envía eventos estructurados a [Axiom](https://axiom.co) desde dos superficies: el **Worker** (backend) y el **navegador del usuario** (frontend). Cada superficie usa un dataset separado, un token separado y un endpoint de ingest separado.

## Por qué Axiom

Axiom es un servicio de observabilidad enfocado en logs y eventos estructurados. La elección sobre alternativas:

- **No queremos solo errores** (que es donde brilla Sentry): queremos eventos de negocio como "alguien hizo login como artista", "se cargó el catálogo", "una request tardó 800 ms".
- **Queremos JSON estructurado** que se pueda consultar con APL (Axiom Processing Language), no solo stack traces.
- **El plan gratuito** cubre con sobra el volumen de un proyecto académico.
- **La integración es trivial**: un POST a un endpoint con un Bearer token y nada más, sin SDKs pesados.

## Arquitectura del flujo

```text
┌──────────────────┐
│   Navegador      │
│  monitoring.ts   │
└────────┬─────────┘
         │ POST /api/monitor
         │ (sendBeacon)
         ▼
┌──────────────────────────────────────────────┐
│  Cloudflare Pages Function /api/monitor.js   │
│  AXIOM_TOKEN_FRONTEND                        │
│  VITE_AXIOM_INGEST_URL                       │
└────────┬─────────────────────────────────────┘
         │ POST + Bearer token
         ▼
┌──────────────────┐
│ Axiom Dataset    │
│ galeria-frontend │
└──────────────────┘

┌──────────────────┐
│ Worker (handler) │
│ src/axiom.js     │
└────────┬─────────┘
         │ ctx.waitUntil(POST)
         ▼
┌──────────────────────────────────────────────┐
│  AXIOM_TOKEN_BACKEND                         │
│  AXIOM_INGEST_URL_BACKEND                    │
└────────┬─────────────────────────────────────┘
         │
         ▼
┌──────────────────┐
│ Axiom Dataset    │
│ galeria-backend  │
└──────────────────┘
```

## Variables de entorno necesarias

### Worker (configurar con `wrangler secret put`)

```bash
cd backend

# Dev
wrangler secret put AXIOM_TOKEN_BACKEND --env dev
wrangler secret put AXIOM_INGEST_URL_BACKEND --env dev

# Producción
wrangler secret put AXIOM_TOKEN_BACKEND --env production
wrangler secret put AXIOM_INGEST_URL_BACKEND --env production
```

### Pages (configurar desde el dashboard de Cloudflare Pages)

En **Pages > paaginaludos-devops > Settings > Environment variables**, agrega para Production:

| Variable                  | Valor                                                        |
|---------------------------|--------------------------------------------------------------|
| `AXIOM_TOKEN_FRONTEND`    | Token de Axiom (encrypted)                                   |
| `VITE_AXIOM_INGEST_URL`   | `https://api.axiom.co/v1/datasets/galeria-frontend/ingest`   |

Y para Preview, los equivalentes apuntando a tu dataset de dev.

### GitHub Actions (para deploys)

Como secrets en `Settings > Secrets and variables > Actions` del repo:

| Secret                       | Para qué se usa                                |
|------------------------------|------------------------------------------------|
| `CLOUDFLARE_API_TOKEN`       | Wrangler deploy del Worker                      |
| `CLOUDFLARE_ACCOUNT_ID`      | Wrangler deploy del Worker                      |
| `AXIOM_TOKEN_BACKEND`        | Se inyecta como secret del Worker en deploy     |
| `AXIOM_INGEST_URL_BACKEND`   | Se inyecta como secret del Worker en deploy     |

## Eventos que se generan

### Desde el backend (Worker)

| Evento              | Cuándo se genera                          | Level         |
|---------------------|-------------------------------------------|---------------|
| `http_request`      | En cada request (terminada con éxito o no) | info/warn/error según status |
| `login_success`     | Login con credenciales válidas             | info          |
| `login_failed`      | Login con credenciales inválidas           | warn          |
| `unhandled_error`   | Excepción no atrapada en el handler        | error         |
| `client_event`      | Forward de un evento del frontend          | varía         |

### Desde el frontend (Navegador)

| Evento                          | Cuándo se genera                                   |
|---------------------------------|----------------------------------------------------|
| `app_loaded`                    | Carga inicial de la app                            |
| `artworks_loaded`               | El catálogo terminó de cargar (incluye `duration_ms`) |
| `artworks_load_failed`          | Falla en `fetchArtworks()`                         |
| `login_success`                 | Login exitoso desde el formulario                  |
| `login_failed`                  | Login fallido desde el formulario                  |
| `logout`                        | Click en "Salir"                                   |
| `client_error`                  | `window.addEventListener('error')` capturó algo    |
| `client_unhandled_rejection`    | Promise rechazada sin catch                        |
