# Analisis Tecnico: Ratings Interactivos en Frontend

**Version**: 1.0
**Fecha**: 2026-03-05
**Alcance**: Backend (bug fix) + Frontend (UI interactiva)
**Estado**: Listo para implementar

---

## Problema

El sistema de ratings tiene el backend 100% implementado y los tipos/servicios del frontend creados, pero no existe UI interactiva para que el usuario califique un curso. `StarRating` es solo visual (readonly), `CourseDetail` no muestra ratings y no hay componente que orqueste la logica de calificacion.

Adicionalmente existe un bug de contrato entre backend y frontend que bloquea la carga del rating previo de un usuario.

---

## Impacto Arquitectural

### Backend
- Un unico bug a corregir: respuesta incorrecta en `GET /courses/{course_id}/ratings/user/{user_id}`
- Ningun cambio de modelos, migraciones ni servicios necesario

### Frontend
- `StarRating`: agregar interactividad (click, hover) manteniendo modo readonly
- Nuevo componente `RatingWidget`: Client Component que orquesta toda la logica
- `CourseDetail`: integrar `RatingWidget` sin romper arquitectura Server Component
- Sin cambios en servicios ni tipos (ya completos)

### Base de Datos
- Sin cambios. Esquema ya implementado con `course_ratings`, soft delete y upsert.

---

## Estado Actual — Lo Que Ya Existe

### Backend (completo)
```
POST   /courses/{course_id}/ratings           → upsert (crea o actualiza)
GET    /courses/{course_id}/ratings           → lista ratings activos
GET    /courses/{course_id}/ratings/stats     → average, total, distribucion
GET    /courses/{course_id}/ratings/user/{user_id} → rating de un usuario
PUT    /courses/{course_id}/ratings/{user_id} → actualizar rating
DELETE /courses/{course_id}/ratings/{user_id} → soft delete
GET    /courses                               → incluye average_rating y total_ratings
GET    /courses/{slug}                        → incluye average_rating, total_ratings, rating_distribution
```

### Frontend (completo, sin usar)
```
Frontend/src/types/rating.ts        → CourseRating, RatingRequest, RatingStats, RatingState, ApiError
Frontend/src/services/ratingsApi.ts → getRatingStats, getCourseRatings, getUserRating,
                                      createRating, updateRating, deleteRating
```

### Frontend (parcial)
```
StarRating.tsx      → renderizado visual OK, sin interactividad, sin 'use client'
CourseDetail.tsx    → no muestra ratings en absoluto
types/index.ts      → Course tiene average_rating? y total_ratings? opcionales
```

---

## Bug Critico: Contrato Backend/Frontend

**Endpoint afectado:** `GET /courses/{course_id}/ratings/user/{user_id}`

**Situacion actual:**
- Backend retorna `HTTP 204 No Content` cuando el usuario no tiene rating
- `ratingsApi.getUserRating()` captura `ApiError con status 404` para retornar `null`
- Un 204 no tiene body ni `Content-Type: application/json`
- `handleApiResponse` falla con `ApiError('Invalid response format', 204)` que NO es capturado
- Resultado: el widget no puede cargar el estado previo del usuario

**Correccion:** Cambiar 204 por `HTTPException(status_code=404)` en el handler.

---

## Propuesta de Solucion

### Arquitectura SSR/CSR Boundary

```
app/course/[slug]/page.tsx         [Server Component]
  └── CourseDetailComponent        [Server Component]
        ├── header con datos SSR
        ├── lista de clases
        └── RatingWidget           [Client Component] ← boundary aqui
              └── StarRating       [Client Component]
```

`CourseDetail` permanece Server Component. `RatingWidget` crea el boundary CSR automaticamente al tener `'use client'`. `StarRating` necesita `'use client'` para manejar eventos del navegador.

### Manejo de user_id sin autenticacion

Sin sistema de auth, usar `localStorage` para persistir un ID numerico por browser.

```
clave localStorage: 'platziflix_user_id'
valor: entero positivo generado con Math.floor(Math.random() * 1000000) + 1
```

La lectura debe ocurrir exclusivamente dentro de `useEffect(() => {}, [])` para evitar errores de hidratacion SSR (el servidor no tiene acceso a `localStorage`).

---

## Plan de Implementacion

### Orden de Ejecucion

```
Tarea 1: Bug Fix Backend
    |
    v
Tarea 2: StarRating interactivo
    |
    v
Tarea 3: RatingWidget (nuevo)
    |
    v
Tarea 4: CourseDetail integra RatingWidget
```

---

### Tarea 1 — Bug Fix Backend

**Archivo:** `Backend/app/main.py`
**Linea aproximada:** ~338

**Cambio:**

Localizar el handler `get_user_course_rating`. Cuando `rating is None`, cambiar:

```python
# ANTES (incorrecto)
raise HTTPException(status_code=status.HTTP_204_NO_CONTENT)

# DESPUES (correcto)
raise HTTPException(
    status_code=status.HTTP_404_NOT_FOUND,
    detail=f"No rating found for user {user_id} on course {course_id}"
)
```

**Criterio de exito:**
```bash
curl -s -o /dev/null -w "%{http_code}" \
  http://localhost:8000/courses/1/ratings/user/99999
# Esperado: 404
```

---

### Tarea 2 — StarRating Interactivo

**Archivo:** `Frontend/src/components/StarRating/StarRating.tsx`

**Cambios:**

**2.1** Agregar `'use client'` como primera linea (antes de imports)

**2.2** Agregar prop `onRate` a la interfaz:
```typescript
onRate?: (rating: number) => void
```

**2.3** Agregar estado interno de hover:
```typescript
const [hoverRating, setHoverRating] = useState(0)
```

**2.4** Calcular el valor de display antes del return:
```typescript
const displayRating = hoverRating > 0 ? hoverRating : rating
```
Usar `displayRating` en lugar de `rating` al calcular `getStarFillState`.

**2.5** Agregar handlers en el contenedor de estrellas cuando `!readonly`:
```typescript
onMouseLeave={() => !readonly && setHoverRating(0)}
```

En cada `<span>` de estrella:
```typescript
onClick={() => !readonly && onRate?.(star)}
onMouseEnter={() => !readonly && setHoverRating(star)}
```

**2.6** Agregar clase condicional al contenedor:
```typescript
className={`${styles.stars} ${!readonly ? styles.interactive : ''}`}
```

**2.7** En `StarRating.module.scss` agregar:
```scss
.interactive {
  cursor: pointer;
}
```

**Criterio de exito:**
- `readonly={true}`: comportamiento identico al actual
- `readonly={false}` + hover sobre estrella 3: estrellas 1-3 iluminadas
- `readonly={false}` + click en estrella 4: `onRate(4)` ejecutado
- Mouse sale del componente: vuelve al valor de `rating` prop

---

### Tarea 3 — Crear RatingWidget (archivo nuevo)

**Archivos a crear:**
- `Frontend/src/components/RatingWidget/RatingWidget.tsx`
- `Frontend/src/components/RatingWidget/RatingWidget.module.scss`

**Props:**
```typescript
interface RatingWidgetProps {
  courseId: number
  initialAverage: number
  initialTotal: number
}
```

**Estado interno:**
```typescript
const [userId, setUserId] = useState<number | null>(null)
const [userRating, setUserRating] = useState(0)
const [displayAverage, setDisplayAverage] = useState(initialAverage)
const [displayTotal, setDisplayTotal] = useState(initialTotal)
const [ratingState, setRatingState] = useState<RatingState>('idle')
const [errorMessage, setErrorMessage] = useState<string | null>(null)
```

**useEffect de inicializacion (ejecuta solo en cliente):**
```typescript
useEffect(() => {
  // 1. Obtener o generar userId
  const stored = localStorage.getItem('platziflix_user_id')
  const id = stored
    ? parseInt(stored)
    : Math.floor(Math.random() * 1000000) + 1
  if (!stored) localStorage.setItem('platziflix_user_id', String(id))
  setUserId(id)

  // 2. Cargar rating previo del usuario
  ratingsApi.getUserRating(courseId, id)
    .then(rating => {
      if (rating) setUserRating(rating.rating)
    })
    .catch(err => {
      // 404 = sin rating previo, es esperado, no mostrar error
      if (!(err instanceof ApiError && err.status === 404)) {
        console.error('Error cargando rating del usuario:', err)
      }
    })
}, [courseId])
```

**Handler handleRate:**
```typescript
const handleRate = async (rating: number) => {
  if (!userId || ratingState === 'loading') return

  setRatingState('loading')
  try {
    await ratingsApi.createRating(courseId, { user_id: userId, rating })
    setUserRating(rating)

    const stats = await ratingsApi.getRatingStats(courseId)
    setDisplayAverage(stats.average_rating)
    setDisplayTotal(stats.total_ratings)

    setRatingState('success')
    setTimeout(() => setRatingState('idle'), 2000)
  } catch (err) {
    const msg = err instanceof ApiError ? err.message : 'Error al guardar calificacion'
    setErrorMessage(msg)
    setRatingState('error')
    setTimeout(() => {
      setRatingState('idle')
      setErrorMessage(null)
    }, 3000)
  }
}
```

**JSX (estructura):**
```
<div className={styles.ratingWidget}>
  <!-- Seccion: rating global del curso -->
  <div className={styles.globalStats}>
    <span>Calificacion del curso</span>
    <StarRating rating={displayAverage} totalRatings={displayTotal} showCount readonly />
  </div>

  <!-- Seccion: rating del usuario -->
  <div className={styles.userRating}>
    <span>Tu calificacion</span>
    {userId === null
      ? <div className={styles.skeleton} />  // estado transitorio de hidratacion
      : <StarRating rating={userRating} readonly={false} onRate={handleRate} />
    }
    {ratingState === 'loading' && <span>Guardando...</span>}
    {ratingState === 'success' && <span className={styles.success}>Calificacion guardada</span>}
    {ratingState === 'error' && <span className={styles.error}>{errorMessage}</span>}
  </div>
</div>
```

**Criterio de exito:**
- Primer render: muestra `initialAverage` e `initialTotal` sin parpadeo
- Post-hidratacion: si el usuario ya voto, las estrellas del usuario se iluminan
- Click en estrella: estado loading → success → idle, promedio global actualizado
- Error simulado: mensaje aparece y desaparece sin romper la UI
- Recarga de pagina: rating previo del usuario se recupera de localStorage + API

---

### Tarea 4 — Integrar en CourseDetail

**Archivo:** `Frontend/src/components/CourseDetail/CourseDetail.tsx`

**Verificacion previa:** `CourseDetail` extiende `Course` que tiene `id`, `average_rating?` y `total_ratings?`. No se requieren cambios de tipos.

**Cambios:**

**4.1** Agregar import (sin `'use client'` — el componente sigue siendo Server Component):
```typescript
import { RatingWidget } from '@/components/RatingWidget/RatingWidget'
```

**4.2** Agregar en el JSX dentro de `courseInfo`, despues de la descripcion:
```tsx
<RatingWidget
  courseId={course.id}
  initialAverage={course.average_rating ?? 0}
  initialTotal={course.total_ratings ?? 0}
/>
```

**4.3 Decision de arquitectura:** NO agregar `StarRating` adicional en el header. `RatingWidget` ya muestra las estadisticas globales. Duplicar el dato crearia inconsistencia visual cuando `RatingWidget` actualiza el promedio (el header SSR no se re-renderiza).

**Criterio de exito:**
- `CourseDetail` sigue siendo Server Component (sin `'use client'`)
- La pagina de detalle carga con datos de rating visibles inmediatamente (SSR)
- El widget es funcional al interactuar
- Sin errores de hidratacion en consola del navegador
- Sin errores de TypeScript

---

## Archivos Modificados / Creados

| # | Archivo | Accion | Dependencia |
|---|---------|--------|-------------|
| 1 | `Backend/app/main.py` | Modificar linea ~338 | Ninguna |
| 2 | `Frontend/src/components/StarRating/StarRating.tsx` | Modificar | Ninguna |
| 3 | `Frontend/src/components/RatingWidget/RatingWidget.tsx` | **Crear** | Tarea 2 |
| 4 | `Frontend/src/components/RatingWidget/RatingWidget.module.scss` | **Crear** | Tarea 3 |
| 5 | `Frontend/src/components/CourseDetail/CourseDetail.tsx` | Modificar | Tarea 3 |

**Archivos que NO se modifican:**
- `Frontend/src/services/ratingsApi.ts`
- `Frontend/src/types/rating.ts`
- `Frontend/src/types/index.ts`
- `Frontend/src/app/course/[slug]/page.tsx`
- Modelos, migraciones, servicios del Backend

---

## Consideraciones de Seguridad y Calidad

- El `user_id` de localStorage no es seguro para produccion — es un placeholder hasta implementar auth
- El `POST /ratings` hace upsert, no hay riesgo de duplicados por doble click
- Los errores de red nunca deben dejar el componente en estado `loading` indefinido (timeouts en catch)
- Nunca leer `localStorage` fuera de `useEffect` — riesgo de error SSR
- El rango `1..1,000,000` para user_id generado cabe en `INTEGER` de PostgreSQL (max ~2.1B)
