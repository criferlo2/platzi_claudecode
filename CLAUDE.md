# Platziflix — Contexto del Proyecto

## Descripcion General

Platziflix es una plataforma de cursos online estilo Netflix con arquitectura multi-plataforma:
- **Backend**: API REST con FastAPI + PostgreSQL (fuente unica de datos)
- **Frontend**: Aplicacion web con Next.js 15
- **Mobile Android**: App nativa Kotlin + Jetpack Compose
- **Mobile iOS**: App nativa Swift + SwiftUI

Todos los clientes consumen exclusivamente el Backend via HTTP REST en `http://localhost:8000`.

---

## Estructura del Repositorio

```
claude-code/
├── CLAUDE.md
├── Backend/                    # API FastAPI + PostgreSQL (Docker)
│   ├── Makefile                # Comandos de gestion del proyecto
│   ├── docker-compose.yml
│   ├── Dockerfile
│   ├── pyproject.toml          # Dependencias (UV)
│   └── app/
│       ├── main.py             # Endpoints FastAPI
│       ├── core/config.py      # Settings (env vars)
│       ├── db/base.py          # Engine SQLAlchemy + get_db
│       ├── db/seed.py          # Datos de prueba
│       ├── models/             # SQLAlchemy ORM models
│       ├── schemas/            # Pydantic schemas (request/response)
│       ├── services/           # Business logic (CourseService)
│       ├── alembic/versions/   # Migraciones de DB
│       └── tests/              # Tests con pytest
├── Frontend/                   # Next.js 15 App Router
│   └── src/
│       ├── app/                # Rutas (Server Components)
│       ├── components/         # Componentes React
│       ├── services/           # Llamadas a la API
│       └── types/              # Interfaces TypeScript
└── Mobile/
    ├── PlatziFlixAndroid/      # Kotlin app
    └── PlatziFlixiOS/          # Swift app
```

---

## Backend

### Stack
- FastAPI, Python, SQLAlchemy 2.0, Alembic, PostgreSQL 15, Docker, UV

### Modelos de Datos (SQLAlchemy)

**Importante**: No existe un modelo `Class` separado. El modelo `Lesson` cumple el rol de "clase/leccion" y es lo que el endpoint `/classes/{id}` devuelve consultando la tabla `lessons`.

```
Course         (courses)
  - id, name, description, thumbnail, slug
  - deleted_at (soft delete)
  - average_rating [property], total_ratings [property]
  ↕ M:M via course_teachers → Teacher
  ↓ 1:N → Lesson
  ↓ 1:N → CourseRating

Teacher        (teachers)
  - id, name, bio, photo

Lesson         (lessons)        ← tambien expuesto como "class" en la API
  - id, course_id, name, description, slug, video_url
  - deleted_at

CourseRating   (course_ratings)
  - id, course_id, user_id, rating (1-5)
  - created_at, updated_at, deleted_at (soft delete)
  - UNIQUE(course_id, user_id) para rating activo por usuario
  - CHECK(rating >= 1 AND rating <= 5)
```

### API Endpoints Completos

```
# Core
GET  /                                        → bienvenida
GET  /health                                  → health check + DB connectivity

# Cursos
GET  /courses                                 → lista de cursos con rating stats
GET  /courses/{slug}                          → detalle del curso (teachers, lessons, ratings)
GET  /classes/{class_id}                      → detalle de clase (consulta tabla lessons)

# Ratings (CRUD completo)
POST   /courses/{course_id}/ratings           → crear o actualizar rating (upsert)
GET    /courses/{course_id}/ratings           → listar ratings activos del curso
GET    /courses/{course_id}/ratings/stats     → estadisticas (avg, total, distribucion 1-5)
GET    /courses/{course_id}/ratings/user/{user_id} → rating de un usuario especifico
PUT    /courses/{course_id}/ratings/{user_id} → actualizar rating existente
DELETE /courses/{course_id}/ratings/{user_id} → soft delete del rating
```

#### Respuesta GET /courses (con ratings)
```json
[{"id": 1, "name": "...", "description": "...", "thumbnail": "...", "slug": "...",
  "average_rating": 4.35, "total_ratings": 142}]
```

#### Respuesta GET /courses/{slug}
```json
{"id": 1, "name": "...", "slug": "...", "teacher_id": [1, 2],
 "classes": [{"id": 1, "name": "...", "description": "...", "slug": "..."}],
 "average_rating": 4.35, "total_ratings": 142,
 "rating_distribution": {"1": 5, "2": 10, "3": 25, "4": 50, "5": 52}}
```

### Arquitectura Backend

```
Endpoint (main.py)
  → Dependency Injection: get_course_service(db) → CourseService(db)
  → CourseService (services/course_service.py)
      → SQLAlchemy ORM (models/)
      → PostgreSQL
```

- Patron **Service Layer**: toda la logica de negocio en `CourseService`
- **Soft delete** en Course, Lesson y CourseRating (campo `deleted_at`)
- Ratings: agregaciones SQL con `func.avg`, `func.count`, `GROUP BY`

### Base de Datos

```
Host: localhost:5432
Database: platziflix_db
User: platziflix_user
Password: platziflix_password
```

### Comandos Backend (todos se ejecutan desde `Backend/`)

**IMPORTANTE**: Verificar que Docker este corriendo antes de ejecutar comandos. Los comandos de `make` ejecutan internamente dentro del contenedor `api` via `docker-compose exec api`.

```bash
make start             # Iniciar Docker Compose (API + DB)
make stop              # Detener contenedores
make restart           # Reiniciar contenedores
make build             # Reconstruir imagenes
make logs              # Ver logs en tiempo real
make clean             # Eliminar contenedores, volumenes e imagenes

make migrate           # Aplicar migraciones Alembic
make create-migration  # Crear nueva migracion (pide mensaje interactivo)
make seed              # Poblar DB con datos de prueba
make seed-fresh        # Limpiar datos y resembrar desde cero
```

Migraciones ubicadas en: `Backend/app/alembic/versions/`

---

## Frontend

### Stack
- Next.js 15 (App Router), React 19, TypeScript, SCSS + CSS Modules, Vitest + RTL

### Estructura de Paginas y Rutas

```
src/app/
  page.tsx                       → Home: grid de cursos (fetch GET /courses)
  course/[slug]/
    page.tsx                     → Detalle del curso (fetch GET /courses/{slug})
    loading.tsx, error.tsx, not-found.tsx
  classes/[class_id]/
    page.tsx                     → Reproductor de video (fetch GET /classes/{id})
```

### Componentes

```
src/components/
  Course/Course.tsx              → Card de curso con thumbnail y StarRating
  CourseDetail/CourseDetail.tsx  → Vista completa con clases y profesores
  StarRating/StarRating.tsx      → Componente de estrellas (visualizacion)
  VideoPlayer/VideoPlayer.tsx    → Reproductor de video embebido
```

### Tipos TypeScript

```typescript
// src/types/index.ts
Course: { id, name, description, thumbnail, slug, average_rating?, total_ratings? }
Class:  { id, title, description, video, duration, slug }
CourseDetail extends Course: { classes: Class[] }
```

### Patrones Frontend

- **Server Components** por defecto: el fetch ocurre en el servidor, no en el cliente
- `cache: "no-store"` en todos los fetches (datos siempre frescos)
- No hay estado global — cada pagina es independiente
- API URL hardcodeada: `http://localhost:8000` (sin variable de entorno)
- Ratings: solo visualizacion implementada. No hay UI para crear/editar ratings.

### Comandos Frontend (ejecutar desde `Frontend/`)

```bash
yarn dev     # Servidor de desarrollo en :3000
yarn build   # Build de produccion
yarn test    # Ejecutar tests con Vitest
yarn lint    # ESLint
```

---

## Mobile Android

### Stack
- Kotlin, Jetpack Compose, Retrofit, Hilt (DI), Coroutines + StateFlow

### Arquitectura: Clean Architecture + MVVM + MVI

```
Presentation/
  courses/
    screen/CourseListScreen.kt      → UI con Jetpack Compose
    viewmodel/CourseListViewModel.kt → StateFlow, maneja eventos MVI
    state/CourseListUiState.kt       → Estado de UI (loading, error, courses)
    components/                      → CourseCard, ErrorMessage, LoadingIndicator

Domain/
  models/Course.kt                  → Modelo de dominio
  repositories/CourseRepository.kt  → Interface del repositorio

Data/
  entities/CourseDTO.kt             → DTO del API
  mappers/CourseMapper.kt           → DTO → Domain model
  network/ApiService.kt             → Interface Retrofit (GET /courses)
  network/NetworkModule.kt          → Configuracion Retrofit
  repositories/RemoteCourseRepository.kt → Implementacion real
  repositories/MockCourseRepository.kt   → Mock para testing

di/AppModule.kt                     → Modulo Hilt
```

**Estado actual**: Solo consume `GET /courses`. No implementa detalle de curso ni ratings.

---

## Mobile iOS

### Stack
- Swift, SwiftUI, URLSession, async/await

### Arquitectura: Clean Architecture + MVVM + Repository Pattern

```
Services/
  NetworkManager.swift            → Cliente HTTP base con URLSession
  NetworkService.swift            → Protocolo del servicio de red
  APIEndpoint.swift, HTTPMethod.swift, NetworkError.swift

Data/
  Entities/
    CourseDTO.swift, TeacherDTO.swift, ClassDetailDTO.swift
  Mapper/
    CourseMapper.swift, TeacherMapper.swift, ClassMapper.swift
  Repositories/
    RemoteCourseRepository.swift  → Implementacion con NetworkManager
    CourseAPIEndpoints.swift      → Enum con endpoints (getAllCourses, getCourseBySlug)

Domain/
  Models/Course.swift, Teacher.swift, Class.swift
  Repositories/CourseRepositoryProtocol.swift

Presentation/
  ViewModels/CourseListViewModel.swift  → @Published, async/await
  Views/
    CourseListView.swift, CourseCardView.swift, DesignSystem.swift
```

**Estado actual**: Consume `GET /courses` y `GET /courses/{slug}`. Mas avanzado que Android. No implementa ratings.

---

## Consideraciones Criticas de Desarrollo

### Modelo de datos vs nomenclatura
- El modelo `Lesson` en Python/DB es lo mismo que "class" en la API y en el Frontend.
- El endpoint `/classes/{id}` consulta `db.query(Lesson)`, NO existe tabla `classes`.
- Al agregar nuevas entidades, usar `Lesson` como referencia de estructura con soft delete.

### Sistema de Ratings
- Implementa **soft delete** (campo `deleted_at`), los datos nunca se borran fisicamente.
- `POST /courses/{id}/ratings` hace **upsert**: si el usuario ya voto, actualiza; si no, crea.
- `user_id` llega del cliente sin autenticacion. Es un placeholder para futura capa de auth.
- El campo `average_rating` en la respuesta de `/courses` se calcula via SQL (`func.avg`), no en Python.

### Sin autenticacion
No existe sistema de autenticacion implementado. `user_id` es enviado directamente por el cliente.

### URLs hardcodeadas
Los tres clientes tienen `http://localhost:8000` hardcodeado. En produccion requeriria variables de entorno.

### Naming conventions
- Python/Backend: `snake_case`
- TypeScript/Frontend: `camelCase` (variables), `PascalCase` (tipos/componentes)
- Kotlin: `PascalCase` (clases), `camelCase` (variables/funciones)
- Swift: `PascalCase` (tipos), `camelCase` (variables/funciones)

---

## URLs del Sistema (desarrollo local)

- Backend API: `http://localhost:8000`
- API Docs (Swagger): `http://localhost:8000/docs`
- Frontend Web: `http://localhost:3000`

---

## Funcionalidades Implementadas

- [x] Catalogo de cursos con grid estilo Netflix
- [x] Detalle de curso con profesores y lista de clases
- [x] Navegacion por slug SEO-friendly
- [x] Reproductor de video integrado
- [x] Sistema de ratings CRUD completo (backend + visualizacion frontend)
- [x] Health check de API y DB
- [x] Apps moviles nativas (Android lista de cursos / iOS lista + detalle)
- [x] Testing en todos los subproyectos

## Funcionalidades Pendientes / Sin Implementar

- [ ] UI para crear/editar ratings en Frontend y Mobile
- [ ] Sistema de autenticacion de usuarios
- [ ] Variables de entorno para URLs de API en clientes
- [ ] Detalle de curso en Android
- [ ] Ratings en Mobile (Android e iOS)
