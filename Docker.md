# Docker

Galería Viva publica una imagen **auxiliar** llamada `galeria-viva-tooling` en Docker Hub. No es una imagen de la aplicación (el sitio se sirve desde Cloudflare Pages, no desde un contenedor) — es una imagen de **tooling** que encapsula el validador de contenido en un entorno reproducible.

## Por qué una imagen Docker si todo es serverless

Tres razones:

1. **La propuesta del proyecto la pedía**: el documento original incluía Docker Hub como entregable.
2. **Validación reproducible**: cualquier persona puede correr `validate-manifest.mjs` contra el catálogo sin instalar Node, sin instalar dependencias, sin preocuparse por la versión.
3. **Hooks pre-commit o pre-push**: equipos que quieran validar contenido antes de hacer push pueden usar la imagen como step en su propio flujo, sin tocar el repo.

## Qué hace la imagen

Por defecto, ejecuta:

```bash
node scripts/validate-manifest.mjs
```

Contra el contenido empaquetado dentro de la imagen (la copia de `assets/data/artworks.json` y `assets/img/` que se hizo en el `docker build`). Esto es útil para detectar regresiones: cada commit a `main` rebuildea la imagen, y si el contenido tiene IDs duplicados o imágenes faltantes, el build falla.

## Dockerfile

```dockerfile
FROM node:20-alpine

LABEL org.opencontainers.image.title="galeria-viva-tooling"
LABEL org.opencontainers.image.description="Tooling reproducible para validar contenido de Galería Viva"
LABEL org.opencontainers.image.licenses="MIT"

# Usuario sin privilegios
RUN addgroup -S galeria && adduser -S galeria -G galeria

WORKDIR /workspace

# Copia solo lo necesario
COPY --chown=galeria:galeria frontend/scripts/        ./scripts/
COPY --chown=galeria:galeria frontend/assets/data/    ./assets/data/
COPY --chown=galeria:galeria frontend/assets/img/     ./assets/img/

USER galeria

ENTRYPOINT ["node"]
CMD ["scripts/validate-manifest.mjs"]
```

Detalles:

- **`node:20-alpine`** porque es chico y suficiente. No necesitamos un stack completo, solo Node.
- **Usuario sin privilegios** (`galeria`) por seguridad: si alguien encuentra una forma de ejecutar código en la imagen, no es root.
- **Sin `npm install`**: el script `validate-manifest.mjs` no tiene dependencias externas (solo `node:fs`, `node:path`). Esto hace la imagen extremadamente pequeña (~150 MB).
- **`ENTRYPOINT ["node"]` + `CMD ["scripts/validate-manifest.mjs"]`**: separación que permite sobrescribir el script desde `docker run` sin perder el binario de Node.
