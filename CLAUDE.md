# CLAUDE.md — canto

Documento del equipo. Cualquier colaborador, o su sesión de Claude Code, lo lee al entrar. Si algo aquí está desactualizado, se corrige con un PR.

## Qué es

canto es la app de gestión de acordes del equipo de alabanza de **HEC** (organización GitHub `HEC-ORG`). Guarda canciones en ChordPro, transporta de tonalidad, permite leer con zoom en el escenario y organiza las canciones por secciones (verso, coro, puente…).

**Fuente de verdad del producto:** el repo [`hec-specs`](https://github.com/HEC-ORG/hec-specs), que debe estar clonado como carpeta hermana (`../hec-specs`).
- `../hec-specs/canto/PROYECTO.md` tiene el alcance del MVP, las decisiones, el **modelo de datos** y el **contrato de API** vigentes.
- `../hec-specs/canto/<n>-<slug>/` tiene la spec de cada issue.
- `../hec-specs/CANON.md` tiene las reglas del flujo spec-driven.

**MVP:**
- seed con unas 5 canciones ChordPro;
- transposición en el cliente;
- zoom en la vista de lectura;
- canciones seccionadas;
- PWA básica con caché offline;
- escritura protegida con token de admin.

Fuera del MVP: combinar canciones, sincronizar con diapositivas, buscador, notas personales y ediciones temporales.

## Cómo se trabaja: spec-driven con el plugin `hec-sdd`

Instálalo una vez (detalle en el README de hec-specs):
```
/plugin marketplace add HEC-ORG/hec-specs
/plugin install hec-sdd@hec
```

```
Issue canto#12 → /spec canto#12 → PR en hec-specs → merge (= APROBADA)
              → /build 12 (aquí) → /verify 12 (aquí) → PR a dev "… (closes #12)"
```

- **No se programa nada sin una spec aprobada** (su carpeta en `main` de hec-specs). Si la spec no alcanza para implementar, se refina con `/spec canto#12 refinar`; no se inventa comportamiento.
- El avance de cada build vive en `.hec/specs/<n>.json`, dentro de la rama, y lo escribe solo el script del plugin. **Nunca lo edites a mano.** Si una sesión se corta, `/build <n>` retoma desde ahí.
- Cada criterio de aceptación tiene al menos un test con su ID en el nombre: `it("CA-01: …")`. `/verify` lo exige.
- `/estado` muestra el tablero de specs y builds.

## Flujo de Git

| Rama | Rol | Cómo entra código |
|---|---|---|
| `main` | producción (el merge dispara el deploy a prod) | solo PR desde `release` o `hotfix/*` |
| `release` | staging / congelamiento pre-producción | solo PR desde `dev` o `bugfix/*` |
| `dev` | integración continua | PR desde `feature/*` y `bugfix/*` |

- `main` y `release` están protegidas: no se hace push directo, solo merge vía PR revisado.
- Ciclo normal: `feature/*` → PR a `dev`; luego `dev` → PR a `release` (staging); luego `release` → PR a `main` (producción).
- **Bug encontrado en release:** se corta `bugfix/<n>-…` **desde `release`**, se hace PR a `release`, y después de que `release` llegue a `main` se sincroniza el fix a `dev`.
- **Urgencia en producción:** se corta `hotfix/<n>-…` **desde `main`**, se hace PR a `main`, y después se sincroniza a `release` y a `dev`.

## Nomenclatura: un solo número, el del issue

| Qué | Formato | Ejemplo |
|---|---|---|
| Issue | `[Feature] …` / `[Bug] …` | `[Feature] Transponer tonalidad` |
| Labels | `tipo:feature` · `tipo:bug` · `área:backend` · `área:frontend` · `área:diseño` · `área:infra` · `prioridad:alta/media/baja` | |
| Rama | `feature/<n>-<slug>` · `bugfix/<n>-<slug>` · `hotfix/<n>-<slug>` | `feature/12-transponer-tonalidad` |
| Commit | `<tipo>(<alcance>): <descripción en imperativo> (#<n>)` con tipos `feat`, `fix`, `refactor`, `test`, `docs`, `chore` | `feat(songs): agregar transposición de tonalidad (#12)` |
| PR | igual que el commit principal + `closes #<n>` | `feat(songs): agregar transposición de tonalidad (closes #12)` |
| Spec | `hec-specs/canto/<n>-<slug>/` | `canto/12-transponer-tonalidad/` |

Commits y PRs se escriben en español. Los alcances habituales son `songs`, `sections`, `chords`, `web`, `api`, `db`, `infra` y `specs`.

## Stack

| Capa | Tecnología |
|---|---|
| Monorepo | pnpm workspaces + Turborepo · Node 24 LTS (vía `corepack enable`) |
| Backend | Node.js + TypeScript + **Fastify** |
| Base de datos | PostgreSQL + **Drizzle** (migraciones con drizzle-kit, versionadas en el repo) |
| Validación | **Joi**; los schemas van en su propia carpeta |
| Frontend | **Next.js** como PWA (manifest + service worker) |
| Acordes | **chordsheetjs** (parseo ChordPro, secciones y transposición) |
| Tests | Jest para la lógica de negocio crítica, sin porcentaje de cobertura obligatorio |
| Local | Docker Compose (Postgres con volumen nombrado) |

## Estructura de carpetas

```
canto/
├─ apps/
│  ├─ api/                  Fastify
│  │  └─ src/
│  │     ├─ routes/         delgadas: validan con Joi → llaman al service → responden
│  │     ├─ services/       lógica de negocio (secciones, reglas)
│  │     ├─ repositories/   acceso a Postgres vía Drizzle (sin lógica de negocio)
│  │     ├─ schemas/        schemas Joi
│  │     └─ db/             schema Drizzle, migraciones, seed
│  └─ web/                  Next.js PWA
├─ packages/
│  ├─ shared-types/         tipos de la API compartidos (Song, Section, enums, ApiError)
│  └─ chords/               wrapper de chordsheetjs: parseo de secciones + transposición (web y api)
├─ .hec/specs/              estado de los builds (lo escribe el plugin hec-sdd)
├─ docker-compose.yml
└─ CLAUDE.md
```

## Convenciones de código

- TypeScript **estricto**. **Nunca `any`**; si hace falta, `unknown` y estrechar el tipo.
- Nombres: `camelCase` para variables y funciones, `PascalCase` para tipos, clases, componentes y enums. Archivos en `kebab-case`.
- **Enums en vez de strings o números mágicos** (`SectionType`, `MusicalKey`…), definidos en `shared-types`.
- **Nada de lógica de negocio en rutas ni en repositorios.** Una ruta valida y delega; un repositorio solo lee y escribe.
- Los tipos de la API se mantienen a mano en `packages/shared-types`, en paralelo a los schemas Joi. Si cambias uno, cambias el otro **y** `PROYECTO.md` en hec-specs (vía `/spec … refinar`).
- `chordpro` es la fuente de verdad. Las `sections` se regeneran al guardar y nunca se editan por separado.
- La transposición ocurre en el cliente (`packages/chords`). No hay endpoint para eso.

**Fuera de alcance:** Inversify o cualquier contenedor de DI, Clean/Hexagonal Architecture completa, multi-tenant, service mesh, Pub/Sub y repos de migraciones separados.

## Contrato de API (resumen)

El detalle y los tipos completos están en `../hec-specs/canto/PROYECTO.md`.

| Método | Ruta | Auth | Respuesta |
|---|---|---|---|
| GET | `/api/health` | — | `{ status: "ok" }` |
| GET | `/api/songs` | — | `SongSummary[]` |
| GET | `/api/songs/:id` | — | `Song` |
| POST | `/api/songs` | Bearer | `201 Song` |
| PATCH | `/api/songs/:id` | Bearer | `Song` (regenera las secciones si cambia `chordpro`) |
| DELETE | `/api/songs/:id` | Bearer | `204` |

- Escritura: header `Authorization: Bearer <ADMIN_TOKEN>`, con el token definido en `.env`.
- Errores: formato `ApiError { statusCode, error, message, details? }`.

## Entornos

- **Local:** `docker compose up`. La api se conecta a Postgres por el nombre del servicio (`db:5432`), nunca por IP pública. Las variables van en `.env` (no se versiona) y se copian desde `.env.example`.
- **Staging (`release`) y producción (`main`):** stacks de Docker Compose separados en una VPS ARM (arm64) detrás de un reverse proxy, con backup por `pg_dump` en cron. La VPS es de un tercero: solo se usa para desplegar y no se instalan otros proyectos ahí.
- Las imágenes Docker deben soportar **arm64**.

## Herramientas de IA

- **Plugin `hec-sdd`** (obligatorio): `/spec`, `/build`, `/verify` y `/estado`.
- **claude-mem** (opcional), para memoria persistente entre sesiones. Cada dev lo instala en su máquina:
  ```
  /plugin marketplace add thedotmack/claude-mem
  /plugin install claude-mem@thedotmack
  ```
  Y reinicia Claude Code. Ten en cuenta:
  - agrega unos 3.6k tokens fijos a cada sesión;
  - tiene hooks que se ejecutan en cada llamada a herramientas;
  - trae su propio skill `build`. Para evitar el choque con el de este flujo, usa `/hec-sdd:build`.
- **Figma MCP** (frontend), para leer tokens y specs de diseño desde el Dev Mode de Figma.
- Por ahora **no** se usan Gentle-AI ni Graphify.
