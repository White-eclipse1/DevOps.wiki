<html><head></head><body><h1>Galería Viva — Wiki</h1>
<p>Galería de arte online para artistas emergentes, hosteada en Cloudflare y desplegada automáticamente con cada commit a <code>main</code>. Proyecto final de DevOps que combina frontend visual, edge computing y un pipeline de CI/CD completo.</p>
<h2>El proyecto en una línea</h2>
<p>Una plataforma React + Cloudflare Pages que exhibe el catálogo de obras de Lulú Cárdenas, con backend serverless en Cloudflare Workers + D1, infraestructura como código en Terraform, monitoreo con Axiom y siete pipelines de GitHub Actions.</p>
<h2>Sitio en producción</h2>
<ul>
<li><strong>URL</strong>: <a href="https://paaginaludos-devops.pages.dev/">https://paaginaludos.pages.dev/</a></li>
<li><strong>Rutas principales</strong>:
<ul>
<li><code>/customer</code> — vista cliente con home, obra destacada, sobre el artista, proceso, testimonios y contacto</li>
<li><code>/gallery</code> — galería pública filtrable por tipo, colección, disponibilidad y búsqueda</li>
<li><code>/artist</code> — panel editorial para revisar inventario, editar fichas y disponibilidad</li>
</ul>
</li>
</ul>
<h2>Credenciales demo</h2>
<p>Hay dos roles disponibles para probar la app:</p>
<pre><code class="language-text">Cliente
correo:   cliente@galeriaviva.local
password: cliente123

Artista
correo:   artista@galeriaviva.local
password: artista123
</code></pre>
<p>Según el rol con el que entres, React decide automáticamente si te lleva al panel cliente o al panel artista.</p>
<h2>Stack en un vistazo</h2>

Capa | Tecnología
-- | --
Frontend | React 19 + Vite 6 + TypeScript
Hosting frontend | Cloudflare Pages
Backend | Cloudflare Worker (art-worker)
Base de datos | Cloudflare D1 (art-db)
Pages Functions | frontend/functions/api/* (login, monitor)
Infraestructura | Terraform + provider Cloudflare 4.x
CI/CD | GitHub Actions (7 workflows)
Tooling Docker | galeria-viva-tooling en Docker Hub
Monitoreo | Axiom (datasets para backend y frontend)
Pruebas | Vitest (backend + frontend)


<h2>Cómo está organizado este wiki</h2>
<ul>
<li><strong><a href="https://claude.ai/chat/Arquitectura">Arquitectura</a></strong> — componentes, diagrama y cómo se relacionan</li>
<li><strong><a href="https://claude.ai/chat/Estructura-del-Repositorio">Estructura del Repositorio</a></strong> — qué hace cada carpeta y archivo</li>
<li><strong><a href="https://claude.ai/chat/Setup-Local">Setup Local</a></strong> — cómo levantar el proyecto en tu máquina</li>
<li><strong><a href="https://claude.ai/chat/API-Reference">API Reference</a></strong> — endpoints del Worker y de Pages Functions</li>
<li><strong><a href="https://claude.ai/chat/Base-de-Datos">Base de Datos</a></strong> — schema de D1, migraciones y seed</li>
<li><strong><a href="https://claude.ai/chat/Monitoreo-con-Axiom">Monitoreo con Axiom</a></strong> — eventos, variables y debugging</li>
<li><strong><a href="https://claude.ai/chat/CI-CD-Pipeline">CI/CD Pipeline</a></strong> — los 7 workflows de GitHub Actions</li>
<li><strong><a href="https://claude.ai/chat/Infraestructura">Infraestructura</a></strong> — Terraform y Cloudflare</li>
<li><strong><a href="https://claude.ai/chat/Docker">Docker</a></strong> — imagen <code>galeria-viva-tooling</code></li>
<li><strong><a href="https://claude.ai/chat/Pruebas-y-Validacion">Pruebas y Validación</a></strong> — tests unitarios, smoke y validate-manifest</li>
<li><strong><a href="https://claude.ai/chat/Branching-y-Workflow">Branching y Workflow</a></strong> — estrategia de ramas y commits</li>
</ul>
<h2>Estado del proyecto</h2>
<p>El proyecto entrega lo definido en la propuesta original:</p>
<ul>
<li>Sitio en Cloudflare Pages con deploy automático desde <code>main</code></li>
<li>Worker independiente para la API + D1 para metadata</li>
<li>Catálogo versionado en <code>frontend/assets/data/artworks.json</code> (24 obras semilla)</li>
<li>Pipeline completo de CI/CD con ambientes dev y prod separados</li>
<li>Imagen Docker publicada para validación reproducible de contenido</li>
<li>Pruebas unitarias y smoke tests automatizados diariamente</li>
<li>Observabilidad con Axiom desde backend y frontend</li>
</ul></body></html># Galería Viva — Wiki

Galería de arte online para artistas emergentes, hosteada en Cloudflare y desplegada automáticamente con cada commit a `main`. Proyecto final de DevOps que combina frontend visual, edge computing y un pipeline de CI/CD completo.

## El proyecto en una línea

Una plataforma React + Cloudflare Pages que exhibe el catálogo de obras de Lulú Cárdenas, con backend serverless en Cloudflare Workers + D1, infraestructura como código en Terraform, monitoreo con Axiom y siete pipelines de GitHub Actions.

## Sitio en producción

- **URL**: <https://paaginaludos-devops.pages.dev/>
- **Rutas principales**:
  - `/customer` — vista cliente con home, obra destacada, sobre el artista, proceso, testimonios y contacto
  - `/gallery` — galería pública filtrable por tipo, colección, disponibilidad y búsqueda
  - `/artist` — panel editorial para revisar inventario, editar fichas y disponibilidad

## Credenciales demo

Hay dos roles disponibles para probar la app:

```text
Cliente
correo:   cliente@galeriaviva.local
password: cliente123

Artista
correo:   artista@galeriaviva.local
password: artista123
```

Según el rol con el que entres, React decide automáticamente si te lleva al panel cliente o al panel artista.

## Stack en un vistazo

| Capa             | Tecnología                                  |
|------------------|---------------------------------------------|
| Frontend         | React 19 + Vite 6 + TypeScript              |
| Hosting frontend | Cloudflare Pages                            |
| Backend          | Cloudflare Worker (`art-worker`)            |
| Base de datos    | Cloudflare D1 (`art-db`)                    |
| Pages Functions  | `frontend/functions/api/*` (login, monitor) |
| Infraestructura  | Terraform + provider Cloudflare 4.x         |
| CI/CD            | GitHub Actions (7 workflows)                |
| Tooling Docker   | `galeria-viva-tooling` en Docker Hub        |
| Monitoreo        | Axiom (datasets para backend y frontend)    |
| Pruebas          | Vitest (backend + frontend)                 |

## Cómo está organizado este wiki

- **[[Arquitectura](https://claude.ai/chat/Arquitectura)](Arquitectura)** — componentes, diagrama y cómo se relacionan
- **[[Estructura del Repositorio](https://claude.ai/chat/Estructura-del-Repositorio)](Estructura-del-Repositorio)** — qué hace cada carpeta y archivo
- **[[Setup Local](https://claude.ai/chat/Setup-Local)](Setup-Local)** — cómo levantar el proyecto en tu máquina
- **[[API Reference](https://claude.ai/chat/API-Reference)](API-Reference)** — endpoints del Worker y de Pages Functions
- **[[Base de Datos](https://claude.ai/chat/Base-de-Datos)](Base-de-Datos)** — schema de D1, migraciones y seed
- **[[Monitoreo con Axiom](https://claude.ai/chat/Monitoreo-con-Axiom)](Monitoreo-con-Axiom)** — eventos, variables y debugging
- **[[CI/CD Pipeline](https://claude.ai/chat/CI-CD-Pipeline)](CI-CD-Pipeline)** — los 7 workflows de GitHub Actions
- **[[Infraestructura](https://claude.ai/chat/Infraestructura)](Infraestructura)** — Terraform y Cloudflare
- **[[Docker](https://claude.ai/chat/Docker)](Docker)** — imagen `galeria-viva-tooling`
- **[[Pruebas y Validación](https://claude.ai/chat/Pruebas-y-Validacion)](Pruebas-y-Validacion)** — tests unitarios, smoke y validate-manifest
- **[[Branching y Workflow](https://claude.ai/chat/Branching-y-Workflow)](Branching-y-Workflow)** — estrategia de ramas y commits

## Estado del proyecto

El proyecto entrega lo definido en la propuesta original:

- Sitio en Cloudflare Pages con deploy automático desde `main`
- Worker independiente para la API + D1 para metadata
- Catálogo versionado en `frontend/assets/data/artworks.json` (24 obras semilla)
- Pipeline completo de CI/CD con ambientes dev y prod separados
- Imagen Docker publicada para validación reproducible de contenido
- Pruebas unitarias y smoke tests automatizados diariamente
- Observabilidad con Axiom desde backend y frontend<html><head></head><body><h1>Galería Viva — Wiki</h1>
<p>Galería de arte online para artistas emergentes, hosteada en Cloudflare y desplegada automáticamente con cada commit a <code>main</code>. Proyecto final de DevOps que combina frontend visual, edge computing y un pipeline de CI/CD completo.</p>
<h2>El proyecto en una línea</h2>
<p>Una plataforma React + Cloudflare Pages que exhibe el catálogo de obras de Lulú Cárdenas, con backend serverless en Cloudflare Workers + D1, infraestructura como código en Terraform, monitoreo con Axiom y siete pipelines de GitHub Actions.</p>
<h2>Sitio en producción</h2>
<ul>
<li><strong>URL</strong>: <a href="https://paaginaludos.pages.dev/">https://paaginaludos.pages.dev/</a></li>
<li><strong>Rutas principales</strong>:
<ul>
<li><code>/customer</code> — vista cliente con home, obra destacada, sobre el artista, proceso, testimonios y contacto</li>
<li><code>/gallery</code> — galería pública filtrable por tipo, colección, disponibilidad y búsqueda</li>
<li><code>/artist</code> — panel editorial para revisar inventario, editar fichas y disponibilidad</li>
</ul>
</li>
</ul>
<h2>Credenciales demo</h2>
<p>Hay dos roles disponibles para probar la app:</p>
<pre><code class="language-text">Cliente
correo:   cliente@galeriaviva.local
password: cliente123

Artista
correo:   artista@galeriaviva.local
password: artista123
</code></pre>
<p>Según el rol con el que entres, React decide automáticamente si te lleva al panel cliente o al panel artista.</p>
<h2>Stack en un vistazo</h2>

Capa | Tecnología
-- | --
Frontend | React 19 + Vite 6 + TypeScript
Hosting frontend | Cloudflare Pages
Backend | Cloudflare Worker (art-worker)
Base de datos | Cloudflare D1 (art-db)
Pages Functions | frontend/functions/api/* (login, monitor)
Infraestructura | Terraform + provider Cloudflare 4.x
CI/CD | GitHub Actions (7 workflows)
Tooling Docker | galeria-viva-tooling en Docker Hub
Monitoreo | Axiom (datasets para backend y frontend)
Pruebas | Vitest (backend + frontend)


<h2>Cómo está organizado este wiki</h2>
<ul>
<li><strong><a href="https://claude.ai/chat/Arquitectura">Arquitectura</a></strong> — componentes, diagrama y cómo se relacionan</li>
<li><strong><a href="https://claude.ai/chat/Estructura-del-Repositorio">Estructura del Repositorio</a></strong> — qué hace cada carpeta y archivo</li>
<li><strong><a href="https://claude.ai/chat/Setup-Local">Setup Local</a></strong> — cómo levantar el proyecto en tu máquina</li>
<li><strong><a href="https://claude.ai/chat/API-Reference">API Reference</a></strong> — endpoints del Worker y de Pages Functions</li>
<li><strong><a href="https://claude.ai/chat/Base-de-Datos">Base de Datos</a></strong> — schema de D1, migraciones y seed</li>
<li><strong><a href="https://claude.ai/chat/Monitoreo-con-Axiom">Monitoreo con Axiom</a></strong> — eventos, variables y debugging</li>
<li><strong><a href="https://claude.ai/chat/CI-CD-Pipeline">CI/CD Pipeline</a></strong> — los 7 workflows de GitHub Actions</li>
<li><strong><a href="https://claude.ai/chat/Infraestructura">Infraestructura</a></strong> — Terraform y Cloudflare</li>
<li><strong><a href="https://claude.ai/chat/Docker">Docker</a></strong> — imagen <code>galeria-viva-tooling</code></li>
<li><strong><a href="https://claude.ai/chat/Pruebas-y-Validacion">Pruebas y Validación</a></strong> — tests unitarios, smoke y validate-manifest</li>
<li><strong><a href="https://claude.ai/chat/Branching-y-Workflow">Branching y Workflow</a></strong> — estrategia de ramas y commits</li>
</ul>
<h2>Estado del proyecto</h2>
<p>El proyecto entrega lo definido en la propuesta original:</p>
<ul>
<li>Sitio en Cloudflare Pages con deploy automático desde <code>main</code></li>
<li>Worker independiente para la API + D1 para metadata</li>
<li>Catálogo versionado en <code>frontend/assets/data/artworks.json</code> (24 obras semilla)</li>
<li>Pipeline completo de CI/CD con ambientes dev y prod separados</li>
<li>Imagen Docker publicada para validación reproducible de contenido</li>
<li>Pruebas unitarias y smoke tests automatizados diariamente</li>
<li>Observabilidad con Axiom desde backend y frontend</li>
</ul></body></html># Galería Viva — Wiki

Galería de arte online para artistas emergentes, hosteada en Cloudflare y desplegada automáticamente con cada commit a `main`. Proyecto final de DevOps que combina frontend visual, edge computing y un pipeline de CI/CD completo.

## El proyecto en una línea

Una plataforma React + Cloudflare Pages que exhibe el catálogo de obras de Lulú Cárdenas, con backend serverless en Cloudflare Workers + D1, infraestructura como código en Terraform, monitoreo con Axiom y siete pipelines de GitHub Actions.

## Sitio en producción

- **URL**: <https://paaginaludos.pages.dev/>
- **Rutas principales**:
  - `/customer` — vista cliente con home, obra destacada, sobre el artista, proceso, testimonios y contacto
  - `/gallery` — galería pública filtrable por tipo, colección, disponibilidad y búsqueda
  - `/artist` — panel editorial para revisar inventario, editar fichas y disponibilidad

## Credenciales demo

Hay dos roles disponibles para probar la app:

```text
Cliente
correo:   cliente@galeriaviva.local
password: cliente123

Artista
correo:   artista@galeriaviva.local
password: artista123
```

Según el rol con el que entres, React decide automáticamente si te lleva al panel cliente o al panel artista.

## Stack en un vistazo

| Capa             | Tecnología                                  |
|------------------|---------------------------------------------|
| Frontend         | React 19 + Vite 6 + TypeScript              |
| Hosting frontend | Cloudflare Pages                            |
| Backend          | Cloudflare Worker (`art-worker`)            |
| Base de datos    | Cloudflare D1 (`art-db`)                    |
| Pages Functions  | `frontend/functions/api/*` (login, monitor) |
| Infraestructura  | Terraform + provider Cloudflare 4.x         |
| CI/CD            | GitHub Actions (7 workflows)                |
| Tooling Docker   | `galeria-viva-tooling` en Docker Hub        |
| Monitoreo        | Axiom (datasets para backend y frontend)    |
| Pruebas          | Vitest (backend + frontend)                 |

## Cómo está organizado este wiki

- **[[Arquitectura](https://claude.ai/chat/Arquitectura)](Arquitectura)** — componentes, diagrama y cómo se relacionan
- **[[Estructura del Repositorio](https://claude.ai/chat/Estructura-del-Repositorio)](Estructura-del-Repositorio)** — qué hace cada carpeta y archivo
- **[[Setup Local](https://claude.ai/chat/Setup-Local)](Setup-Local)** — cómo levantar el proyecto en tu máquina
- **[[API Reference](https://claude.ai/chat/API-Reference)](API-Reference)** — endpoints del Worker y de Pages Functions
- **[[Base de Datos](https://claude.ai/chat/Base-de-Datos)](Base-de-Datos)** — schema de D1, migraciones y seed
- **[[Monitoreo con Axiom](https://claude.ai/chat/Monitoreo-con-Axiom)](Monitoreo-con-Axiom)** — eventos, variables y debugging
- **[[CI/CD Pipeline](https://claude.ai/chat/CI-CD-Pipeline)](CI-CD-Pipeline)** — los 7 workflows de GitHub Actions
- **[[Infraestructura](https://claude.ai/chat/Infraestructura)](Infraestructura)** — Terraform y Cloudflare
- **[[Docker](https://claude.ai/chat/Docker)](Docker)** — imagen `galeria-viva-tooling`
- **[[Pruebas y Validación](https://claude.ai/chat/Pruebas-y-Validacion)](Pruebas-y-Validacion)** — tests unitarios, smoke y validate-manifest
- **[[Branching y Workflow](https://claude.ai/chat/Branching-y-Workflow)](Branching-y-Workflow)** — estrategia de ramas y commits

## Estado del proyecto

El proyecto entrega lo definido en la propuesta original:

- Sitio en Cloudflare Pages con deploy automático desde `main`
- Worker independiente para la API + D1 para metadata
- Catálogo versionado en `frontend/assets/data/artworks.json` (24 obras semilla)
- Pipeline completo de CI/CD con ambientes dev y prod separados
- Imagen Docker publicada para validación reproducible de contenido
- Pruebas unitarias y smoke tests automatizados diariamente
- Observabilidad con Axiom desde backend y frontend