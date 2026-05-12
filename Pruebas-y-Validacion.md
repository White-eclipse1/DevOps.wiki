# Pruebas y Validación

Galería Viva tiene tres capas de pruebas automatizadas: **unitarias** (Vitest en backend y frontend), **validación de contenido** (`validate-manifest.mjs`) y **smoke tests** end-to-end (`smoke-test.mjs`). Todas corren en el pipeline de CI/CD y la mayoría también pueden ejecutarse en local.

## Mapa de pruebas

```text
┌──────────────────────────┬─────────────────────────────────────┐
│  Backend (Vitest)        │  backend/src/worker.test.js          │
│                          │  → 12 tests sobre el handler         │
├──────────────────────────┼─────────────────────────────────────┤
│  Frontend (Vitest)       │  frontend/src/__tests__/             │
│                          │  → artwork-utils.test.ts (27 casos)  │
│                          │  → manifest.test.mjs (9 casos)       │
├──────────────────────────┼─────────────────────────────────────┤
│  Validación de contenido │  frontend/scripts/validate-manifest.mjs │
│                          │  → reglas sobre artworks.json        │
├──────────────────────────┼─────────────────────────────────────┤
│  Smoke tests             │  frontend/scripts/smoke-test.mjs     │
│                          │  → 5 checks contra producción        │
└──────────────────────────┴─────────────────────────────────────┘
```

## Backend: tests del Worker

Archivo: `backend/src/worker.test.js`. Usa Vitest con `environment: "node"`.

**Qué prueba**:

| Test                                          | Verifica                                         |
|-----------------------------------------------|--------------------------------------------------|
| `GET /health` con DB binding                  | status 200, `ok: true`, `bindings.db: true`     |
| `GET /` sin DB binding                        | refleja `bindings.db: false`                     |
| `OPTIONS /login`                              | status 204 con headers CORS                      |
| `POST /login` artista válido                  | status 200, token string, `user.role: "artist"` |
| `POST /login` cliente válido                  | status 200, `user.role: "customer"`             |
| `POST /login` password incorrecto             | status 401, `ok: false`                          |
| `POST /login` role inválido                   | status 401                                       |
| `POST /login` body no-JSON                    | status 400                                       |
| `GET /unknown`                                | status 404                                       |
| `POST /monitor` evento normal                 | status 202, `ok: true`                           |
| `POST /monitor?debug=1` sin Axiom configurado | status 502, `axiom.configured: false`           |



## Frontend: tests de utilidades del catálogo

Archivo: `frontend/src/__tests__/artwork-utils.test.ts`. Prueba las funciones puras de `frontend/src/lib/artwork-utils.ts`.

**Qué prueba**:

- `parseFilter()`: acepta "pintura"/"ceramica"/"disponible", default "all".
- `getCollectionName()`: trimea espacios, regresa "" si no hay colección.
- `sameCollection()`: case-insensitive y space-insensitive.
- `getPrimaryFilteredItems()`: filtros por tipo y disponibilidad.
- `sortItems()`: 4 modos de ordenamiento, manejo correcto de `null` en precio.
- `groupItemsByCollection()`: agrupa por colección y separa los "sin colección".
- `getCollectionOptions()`: cuenta obras por colección.
- `safePrice()`: formato MXN o "Precio a consulta".
- `pickItemsByIds()`: respeta orden pedido, fallback a primeros 6.
- `getAppRoute()`: detecta `/artist`, `/gallery`, `/customer`.
- `artworkTypeLabel()`: "Cerámica" o "Pintura".


## Frontend: tests del validador de manifest

Archivo: `frontend/src/__tests__/manifest.test.mjs`. Prueba `frontend/scripts/validate-manifest.mjs` con fixtures temporales.

**Qué prueba**:

- Acepta un manifest válido (un item bien formado).
- Detecta IDs duplicados.
- Rechaza `type` inválido (ej: "escultura").
- Detecta imágenes faltantes en modo estricto.
- Las imágenes faltantes son solo warning en modo no-estricto (`--no-strict-images`).
- Permite `price: null` y `year: null`.
- Rechaza `price` negativo.
- Cuenta colecciones correctamente.
- Rechaza un manifest que no es array (ej: un objeto suelto).

Cada test crea una carpeta temporal con `mkdtemp`, escribe un `artworks.json` de fixture, copia imágenes falsas y valida. Limpia la carpeta al terminar (incluso si falla, gracias al `try/finally`).

## Validación de contenido (`validate-manifest.mjs`)

Más que un test, es un **guard pre-deploy**: corre en CI y bloquea merges si `artworks.json` tiene problemas.

**Reglas que aplica**:

| Campo         | Regla                                                 |
|---------------|-------------------------------------------------------|
| (estructura)  | Debe ser un array de objetos                          |
| `id`          | Requerido, string no vacío, único en todo el manifest |
| `type`        | Requerido, debe ser `"pintura"` o `"ceramica"`        |
| `title`       | Requerido, string no vacío                            |
| `year`        | Entero o `null`, en rango `[1900, currentYear + 5]`   |
| `medium`      | Requerido, string                                      |
| `size`        | Requerido, string                                      |
| `price`       | Número no negativo o `null`                            |
| `available`   | Booleano                                              |
| `image`       | Requerido, string que apunta a un archivo en `assets/img/` |
| `description` | Requerido, string                                      |
| `collection`  | Opcional, string si está presente                      |
