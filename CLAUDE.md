# BigBros — Project Context

## Overview
Sitio web de sandwichería BigBros con pedidos online y pago por MercadoPago.
- **Live**: https://bigbros-app.vercel.app (admin: `/admin/login`, PIN `4507`)
- **Repo root**: `C:\Users\Administrator\Documents\GitHub\BigBros`
- **App dir**: `bigbros-app/` (submodule — código Next.js)

## Prioridad del proyecto
- **Activo**: `bigbros-app/` (Next.js, deploy Vercel producción)
- **Auxiliares**: `docs/`, `claude-config-backup/`, `.serena/` (no producción)
- **Código nuevo va a**: `bigbros-app/` por defecto. Cualquier otra ubicación requiere razón explícita.

## Stack
- Next.js 16 (App Router) + TypeScript
- Supabase (PostgreSQL + Realtime)
- MercadoPago (pagos)
- Vercel (deploy)
- Tailwind CSS v4 + shadcn/ui style components
- framer-motion (animaciones)

## Build & Deploy
- **Dev**: `cd bigbros-app && npm run dev`
- **Build**: `cd bigbros-app && npm run build`
- **Typecheck**: `cd bigbros-app && npx tsc --noEmit`
- **Lint**: `cd bigbros-app && npm run lint`
- **Deploy**: `/deploy` (Vercel CLI)

## Arquitectura de páginas
```
/                      hero landing
/menu                  catálogo + filtros
/cart                  carrito
/checkout              form + MercadoPago
/orders/[id]           seguimiento realtime
/admin                 panel admin (caja, inventario, turnos, gastos)
```

## API Routes
```
POST /api/checkout       crea preferencia MercadoPago
POST /api/webhooks/mp    actualiza estado pago
GET  /api/orders/[id]    detalle orden
```

## Database (Supabase)
- `categories`, `products`, `proteins`, `extras`
- `customers`, `orders`, `order_items`
- Migraciones: `bigbros-app/supabase/migrations/`

## Gotchas conocidos
- Tailwind v4 instalado pero `globals.css` usa sintaxis v3 (`@tailwind base/components/utilities`)
- `package.json` `"type": "module"` pero `tailwind.config.ts` usa `require()` — usar `import`
- `app/page.tsx` importa `motion` sin usarlo — remover o `'use client'`
- `CartProvider` re-exportado en `lib/hooks/use-cart.ts` ← `lib/context/cart-context.tsx`
- Sin Supabase configurado, páginas menú vacías (handle gracefully)

## Diseño
- Dark `#0A0A0A` (dark-500), Fire `#FF6B35` (fire-500), Electric `#1890FF` (electric-500), Gold `#F59E0B` (gold-500)
- Mobile-first, futurista, framer-motion

---

## Bitácora — REGLA CRÍTICA

> **Cualquier Claude Code que reciba "continua" DEBE leer `bigbros-app/bitacora.md` primero.**

Documento de handover principal. Asume lector = Claude nuevo sin memoria.

### Contenido fijo
1. Estado actual producción
2. Últimos cambios (qué, por qué, problemas, soluciones)
3. Pendientes priorizados
4. Gotchas activos
5. URLs y accesos (sin secretos)

### Cuándo actualizar
- Final de sesión (siempre)
- Post-deploy
- Al encontrar gotcha nuevo

### Formato
```markdown
## YYYY-MM-DD — [Título]
### Estado actual
### Cambios realizados
### Problemas y soluciones
### Pendiente próxima sesión
```

---

## Ciclo de cierre obligatorio

Aplica a: features, fixes, refactors visibles. NO aplica a: WIP, lectura, debug puro.

Orden fijo, sin pedir confirmación:

1. **Actualizar `bigbros-app/bitacora.md`** — entrada con cambios
2. **Verificar** — `cd bigbros-app && npx tsc --noEmit && npm run lint`
3. **Commit** — Conventional Commits, `Co-Authored-By: Claude`
4. **Push** — a `main` (o branch activo)
5. **Deploy** si aplica — `/deploy`
6. **Segunda pasada bitácora** — agregar URL deploy + estado verificado

---

## Workflow

- **Plan mode** para tareas 3+ pasos
- **Subagentes** para research paralelo independiente
- **Verificación antes de done** — typecheck + lint + smoke test UI si aplica
- **Fix root cause, no parches** — diagnosticar antes de retry

## Core principles

- **Simplicity first** — menor cambio que resuelve
- **No laziness** — sin TODOs, sin stubs, sin "implementa luego"
- **Minimal impact** — no tocar archivos no relacionados

---

## Obsidian Mind Vault — segundo cerebro compartido

**Path**: `C:\Users\Administrator\Documents\obsidian-mind\`

### Mapa
- `brain/Gotchas.md` — trampas cross-proyecto
- `brain/Patterns.md` — patrones >2 usos
- `brain/Key Decisions.md` — decisiones irreversibles
- `brain/North Star.md` — visión global
- `brain/Skills.md` — habilidades aprendidas
- `brain/Memories.md` — contexto durable
- `reference/BigBros Architecture.md` — snapshot arquitectónico
- `work/active/<feature>.md` — features en curso
- `work/archive/` — features terminadas
- `work/incidents/` — postmortems

### Inicio sesión
- Leer `brain/Gotchas.md` filtrando `## BigBros — *`
- Leer `brain/Key Decisions.md` si toca arquitectura
- Leer `work/active/<feature>.md` si feature continúa

### Cierre sesión (APPEND, no sobrescribir)
- Trampas → `brain/Gotchas.md`
- Decisiones irreversibles → `brain/Key Decisions.md`
- Patrones >2 usos → `brain/Patterns.md`
- Features abiertos → `work/active/`
- Cambios estructurales → `reference/BigBros Architecture.md`

### Formato caveman comprimido
- Bullets/líneas, sin artículos
- `X → Y` para causalidad
- Abreviaciones: DB/auth/config/req/res/fn/impl
- Errores exactos en backticks

### Reglas
- APPEND, nunca sobrescribir
- Header `## BigBros — <tema>` separa contexto
- Verificar antes de citar (vault puede estar stale)
- No duplicar bitácora (vault = cross-proyecto, bitácora = proyecto)
- Paths con espacios entre comillas

---

## Reglas CLI

- Lee archivos antes de editar; no re-leer salvo cambio
- Skip files >100KB salvo necesario
- Prefer CLI directo (`gh`, `git`, `npm`, `vercel`) sobre MCP equivalents
- Errores: cita mensaje exacto, root cause, fix una vez
- Output: sin saludos/recaps/sign-offs, code blocks con language tag, edits solo líneas cambiadas
- Accuracy: nunca adivinar APIs/versiones/flags/SHAs — leer código o docs

---

## Regla de oro
**"continua" → leer `bigbros-app/bitacora.md` completo antes de tocar archivos.**
