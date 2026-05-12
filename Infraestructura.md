# Infraestructura

La infraestructura de Galería Viva está completamente declarada en Terraform usando el provider de Cloudflare (versión 4.x). Vive en `infra/` y administra tres recursos: el proyecto de Pages, el Worker y la base de datos D1.

## Estructura de Terraform

```text
infra/
├── main.tf                  # Composición de los 3 módulos
├── providers.tf             # Provider Cloudflare 4.x
├── variables.tf             # Variables raíz (40+ variables)
├── .terraform.lock.hcl      # Lock del provider
├── backend.hcl.example      # Plantilla para configurar el estado remoto
│
├── pages/                   # Módulo: Cloudflare Pages Project
│   ├── main.tf
│   └── variables.tf
│
├── workers/                 # Módulo: Cloudflare Worker Script
│   ├── main.tf
│   └── variables.tf
│
└── db/                      # Módulo: Cloudflare D1 Database
    ├── main.tf
    └── variables.tf
```

## Recursos administrados

### 1. Cloudflare Pages Project — `paaginaludos-devops`

Módulo `infra/pages/`. Crea el proyecto de Pages conectado al repo de GitHub. Configura:

- Repositorio: `White-eclipse1/DevOps`
- Branch de producción: `main`
- Build command: `npm run build`
- Build output: `dist`
- Root directory: `frontend`
- PR comments: habilitados
- Preview deployments: todos los branches
- Bindings de D1: `DB` → la base de datos creada en `infra/db/`

Tiene `lifecycle { prevent_destroy = true }` como red de seguridad: si alguien hace un `terraform destroy` accidental, Terraform aborta. Para borrarlo realmente hay que quitar el flag manualmente.

### 2. Cloudflare Worker Script — `art-worker`

Módulo `infra/workers/`. Crea el script del Worker con sus bindings, **pero no su código**. El código lo deploya Wrangler desde el pipeline de CI/CD.

```hcl
resource "cloudflare_workers_script" "script" {
  ...
  content = "export default { fetch: () => new Response('ok') };"
  
  lifecycle {
    ignore_changes = [content]
  }
}
```

El `ignore_changes = [content]` es la clave: Terraform crea el Worker con un placeholder ("ok") y deja que Wrangler reemplace el código en cada deploy sin que Terraform lo considere drift.

Bindings administrados desde Terraform:

- **D1 database binding**: `DB` → ID de la base creada en el módulo `db/`
- **Plain text vars**: lo que sea que esté en `var.worker_vars`
- **Secret text vars**: lo que sea que esté en `var.worker_secrets` (estos viven en `tfstate`, por eso el estado debe ser remoto y encriptado)

### 3. Cloudflare D1 Database — `art-db`

Módulo `infra/db/`. Es **opcional**: solo se crea si `var.create_d1_database = true`. Esto es porque la primera versión del proyecto usaba una base creada manualmente y queríamos poder seguir usándola sin que Terraform intentara recrearla.

Si se crea, el módulo expone el `database_id` como output, que `main.tf` enruta automáticamente al binding del Worker y al binding de Pages.

## Variables principales

Definidas en `infra/variables.tf`. Las más importantes:

| Variable                       | Default              | Para qué                                |
|--------------------------------|----------------------|------------------------------------------|
| `cloudflare_api_token`         | (sin default)        | Token de API para el provider           |
| `cloudflare_account_id`        | (sin default)        | Account ID donde se crean los recursos  |
| `pages_project_name`           | `paaginaludos-devops`| Nombre del Pages Project                 |
| `github_owner`                 | `White-eclipse1`     | Owner del repo conectado a Pages         |
| `github_repo`                  | `DevOps`             | Nombre del repo                          |
| `production_branch`            | `main`               | Branch de producción                     |
| `build_command`                | `npm run build`      | Build command de Pages                   |
| `destination_dir`              | `dist`               | Output del build                         |
| `root_dir`                     | `frontend`           | Root directory                           |
| `worker_name`                  | `paaginaludos-api`   | Nombre del Worker script                 |
| `worker_compatibility_date`    | `2026-01-01`         | Fecha de compatibilidad del runtime      |
| `create_d1_database`           | `false`              | Si Terraform crea la D1 o solo se ata a una existente |
| `database_name`                | `paaginaludos-db`    | Nombre de la D1 a crear (si aplica)      |
| `existing_d1_databases`        | `{ DB = "<id>" }`    | Bindings de D1 ya existentes             |

## Setup del estado remoto

El estado de Terraform contiene secrets (tokens, IDs, valores de variables sensibles). **Nunca debe vivir en Git**. Se usa Terraform Cloud (o S3 + DynamoDB, o cualquier backend remoto).

Configuración inicial:

```bash
cd infra

# Copia el ejemplo y ajusta organization + workspace
cp backend.hcl.example backend.hcl
# Edita backend.hcl con tus valores reales

# Inicializa con el backend remoto
terraform init -reconfigure -backend-config=backend.hcl
```

`backend.hcl` está en `.gitignore` por la misma razón.

> **Importante**: si en algún momento se subió un `tfstate` o un `backend.hcl` a Git por error, hay que:
> 1. Rotar el token de Cloudflare inmediatamente.
> 2. Rotar cualquier secret del Worker.
> 3. Purgar el archivo de la historia con `git filter-repo` o BFG Repo-Cleaner.
> 4. Force-push (con coordinación del equipo).

## Comandos comunes

### Setup completo desde cero

```bash
cd infra

# Configura tus credenciales en un archivo no versionado
cat > terraform.tfvars <<EOF
cloudflare_api_token  = "tu-token-aqui"
cloudflare_account_id = "tu-account-id-aqui"
EOF

terraform init -reconfigure -backend-config=backend.hcl
terraform plan
terraform apply
```

### Cambio quirúrgico (solo Worker, no Pages)

```bash
cd infra
terraform plan -target=module.worker
terraform apply -target=module.worker
```

### Inspeccionar estado actual

```bash
terraform state list
terraform state show module.pages.cloudflare_pages_project.art-shop-website
```

### Importar un recurso existente

Si Pages ya existe (porque se creó desde el dashboard antes que Terraform):

```bash
terraform import module.pages.cloudflare_pages_project.art-shop-website \
  <account_id>/<project_name>
```

## Cómo se conecta Terraform con CI/CD

**Terraform NO corre en CI**. Es una decisión consciente:

- Los recursos de infraestructura cambian rara vez.
- Si un workflow ejecutara `terraform apply` automáticamente, un commit malicioso o un error podría destruir Pages o el Worker.
- El estado vive en Terraform Cloud y solo se aplica desde local con `terraform apply` revisado por humanos.

Lo que sí corre en CI es **el deploy del código del Worker** con Wrangler, que no toca infraestructura: solo reemplaza el contenido del script.

```text
Cambio en código del Worker (backend/src/worker.js)
   → workflow backend-deploy-prod
   → wrangler deploy --env production
   → Terraform no se entera ni le importa

Cambio en infraestructura (infra/main.tf)
   → terraform apply local
   → Pages, Worker o D1 se actualizan
   → ningún workflow se dispara
```

## Recursos pendientes (en backlog)

Según el backlog del proyecto, falta:

- **Cloudflare R2**: bucket para almacenar imágenes fuera del repo (actualmente viven en `frontend/assets/img/` y se versionan con Git). Requeriría un módulo `infra/r2/` y un proceso para migrar las imágenes existentes.
- **Custom domain**: variable `pages_domain` ya está declarada pero no se usa todavía. Falta agregar un recurso `cloudflare_pages_domain` para apuntar un dominio propio al proyecto.
- **Separación real de D1 dev y prod**: actualmente `existing_d1_databases` tiene un solo ID. Cuando se cree la D1 dev real, hay que separar las variables.

## Troubleshooting

**`Error: Provider configuration not present`**: corre `terraform init -reconfigure` antes de cualquier comando.

**`Error: cloudflare_pages_project ... cannot be destroyed because lifecycle.prevent_destroy is set`**: por diseño. Si realmente quieres borrarlo, quita el flag en `infra/pages/main.tf`, aplica y vuelve a poner el flag después.

**`Error: 403 ... insufficient permissions`**: el token de Cloudflare no tiene scope sobre el recurso que estás creando. Los scopes requeridos son: `Account:Cloudflare Pages:Edit`, `Account:Workers Scripts:Edit`, `Account:D1:Edit`, `User:User Details:Read`.

**`Plan` muestra cambios cada vez incluso si no toqué nada**: revisa que no haya diferencias en `compatibility_date`. Si Wrangler en su deploy reciente movió la fecha, Terraform lo detecta. La solución es alinear el valor con lo que Wrangler está usando.
