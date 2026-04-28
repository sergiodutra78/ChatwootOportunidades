# Contexto del Proyecto: Desarrollo sobre Chatwoot

## Por qué estamos trabajando con Chatwoot

Chatwoot es una plataforma open-source de atención al cliente multicanal. La razón de clonar y trabajar sobre las fuentes es identificar y desarrollar **oportunidades de negocio** que puedan construirse dentro o sobre la plataforma Chatwoot — ya sea como customizaciones, integraciones, features adicionales o soluciones verticales para clientes.

El foco de este repositorio es explorar el código fuente para:
- Entender la arquitectura y los puntos de extensión disponibles
- Identificar gaps funcionales donde se puede agregar valor
- Desarrollar features o módulos que se puedan ofrecer como producto o servicio
- Evaluar el esfuerzo de implementación de oportunidades concretas

---

## Stack Tecnológico

| Capa | Tecnología |
|------|-----------|
| Backend | Ruby 3.4.4 + Rails 7.1 |
| Frontend | Vue 3 (Composition API + `<script setup>`) + Vite |
| Estilos | Tailwind CSS |
| Base de datos | PostgreSQL 16 con pgvector |
| Cache / Cola | Redis |
| Jobs en background | Sidekiq |
| Package manager JS | pnpm |
| Versión actual | 4.13.0 |

---

## Estructura del Proyecto

```
chatwoot/
├── app/                  # Código principal Rails + Vue
│   ├── controllers/      # API REST Rails
│   ├── models/           # Modelos ActiveRecord
│   ├── jobs/             # Sidekiq jobs
│   └── javascript/       # Frontend Vue 3
├── enterprise/           # Overlay Enterprise (extiende el OSS)
├── config/               # Configuración Rails
├── db/                   # Migrations y seeds
├── spec/                 # Tests RSpec
├── tests/                # Tests Vitest (frontend)
├── docker/               # Dockerfiles y entrypoints
├── docker-compose.yaml   # Composición de servicios dev
└── .env.example          # Variables de entorno requeridas
```

---

## Cómo Levantar el Ambiente Local

### Opción 1 — Docker Compose (recomendado para empezar rápido)

**Requisitos previos:** Docker Desktop instalado y corriendo.

```bash
# 1. Ir al directorio del proyecto
cd c:\AplicacionesPersonales\ChatwootOportunidad\chatwoot

# 2. Crear el archivo .env copiando el ejemplo
cp .env.example .env

# 3. Generar SECRET_KEY_BASE (necesita Ruby instalado) o usar un valor aleatorio largo
# En Linux/Mac: bundle exec rake secret
# En Windows puedes usar cualquier string hexadecimal largo de 128 caracteres

# 4. Levantar todos los servicios
docker compose up

# 5. En otra terminal, correr las migraciones de base de datos (primera vez)
docker compose exec rails bundle exec rails db:create db:migrate db:seed
```

**Servicios que levanta Docker Compose:**

| Servicio | Puerto | Descripción |
|---------|--------|-------------|
| rails | 3000 | Aplicación principal (acceder a http://localhost:3000) |
| vite | 3036 | Frontend dev server |
| postgres | 5432 | Base de datos PostgreSQL 16 |
| redis | 6379 | Cache y colas |
| sidekiq | — | Procesador de jobs en background |
| mailhog | 8025 | Cliente de email para dev (http://localhost:8025) |

---

### Opción 2 — Desarrollo Nativo (para mayor performance y debugging)

**Requisitos previos:**
- `rbenv` con Ruby **3.4.4** instalado
- Node.js **24.13.0** (via nvm o nodo directo)
- `pnpm` instalado (`npm install -g pnpm`)
- PostgreSQL 16 corriendo localmente
- Redis corriendo localmente
- `overmind` instalado (process manager)

```bash
# 1. Instalar dependencias
bundle install
pnpm install

# 2. Copiar y configurar .env
cp .env.example .env
# Editar .env: cambiar POSTGRES_HOST=localhost, REDIS_URL=redis://localhost:6379

# 3. Crear y migrar base de datos
bundle exec rails db:create db:migrate db:seed

# 4. Levantar todos los procesos
pnpm dev
# o equivalentemente:
overmind start -f Procfile.dev
```

El `Procfile.dev` levanta:
- `backend` → `rails server` en puerto 3000
- `worker` → Sidekiq
- `vite` → Vite dev server

---

## Variables de Entorno Clave (.env)

```bash
SECRET_KEY_BASE=<string_hexadecimal_largo>   # requerido
FRONTEND_URL=http://localhost:3000            # URL de la app
POSTGRES_HOST=postgres                        # 'postgres' para Docker, 'localhost' para nativo
POSTGRES_USERNAME=postgres
POSTGRES_PASSWORD=
REDIS_URL=redis://redis:6379                  # 'redis' para Docker, 'localhost' para nativo
REDIS_PASSWORD=
ENABLE_ACCOUNT_SIGNUP=false
```

---

## Comandos Útiles de Desarrollo

```bash
# Tests
bundle exec rspec spec/path/to/file_spec.rb   # Test Ruby específico
pnpm test                                      # Tests JS/Vue

# Linting
bundle exec rubocop -a                         # Lint + fix Ruby
pnpm eslint:fix                                # Lint + fix JS/Vue

# Base de datos
bundle exec rails db:migrate                   # Aplicar migraciones
bundle exec rails db:seed                      # Poblar datos de prueba

# Consola Rails
bundle exec rails console
```

---

## Notas Importantes para el Desarrollo

1. **Enterprise Edition**: El directorio `enterprise/` extiende el código OSS. Antes de modificar código core, revisar si existe un override en `enterprise/`.

2. **Frontend**: Usar siempre Composition API con `<script setup>`. No escribir CSS custom — solo Tailwind.

3. **Traducciones**: Solo editar `en.yml` (backend) y `en.json` (frontend). Los demás idiomas los maneja la comunidad.

4. **Commits**: Usar Conventional Commits — `feat(scope): descripción`.

5. **pgvector**: La base de datos usa la imagen `pgvector/pgvector:pg16` que soporta búsqueda vectorial (embeddings para IA).

---

## Repositorio Original

- GitHub: https://github.com/chatwoot/chatwoot
- Docs: https://www.chatwoot.com/docs
- Versión clonada: 4.13.0 (shallow clone de `main`)
