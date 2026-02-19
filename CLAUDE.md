# BigBros - Project Context

## Overview
Sitio web de sandwichería BigBros con pedidos online y pago por MercadoPago.
- **Live**: (pendiente deploy)
- **Repo**: C:\Users\Pablo\Documents\Projects\BigBros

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
- **Deploy**: `/deploy` (usa Vercel CLI)

## Arquitectura de páginas
```
/ (hero landing)
/menu (catálogo de productos con filtros por categoría)
/cart (carrito de compras)
/checkout (formulario + MercadoPago)
/orders/[id] (seguimiento de orden en tiempo real)
/admin (panel de administración)
```

## API Routes
```
POST /api/checkout        → crea preferencia de pago en MercadoPago
POST /api/webhooks/mp     → webhook de MercadoPago para actualizar estado
GET  /api/orders/[id]     → detalle de orden
```

## Database (Supabase)
- `categories` - Categorías del menú (Sándwiches, Hamburguesas, Promociones)
- `products` - Productos con base_price, category_id, is_featured
- `proteins` - Proteínas opcionales con precio extra
- `extras` - Ingredientes extras con precio
- `customers` - Datos de clientes
- `orders` - Pedidos con estado y payment_status
- `order_items` - Ítems del pedido con protein y extras seleccionados
- Migraciones en: `bigbros-app/supabase/migrations/`

## Gotchas conocidos
- Tailwind v4 instalado pero globals.css usa sintaxis v3 (`@tailwind base/components/utilities`) — podría requerir ajuste
- `package.json` tiene `"type": "module"` pero `tailwind.config.ts` usa `require()` para el plugin — usar `import` en su lugar
- `app/page.tsx` importa `motion` de framer-motion pero no lo usa — remover o añadir 'use client'
- El CartProvider se re-exporta desde `lib/hooks/use-cart.ts` (que re-exporta desde `lib/context/cart-context.tsx`)
- Sin Supabase configurado, las páginas de menú mostrarán datos vacíos (handle gracefully)

## Principios de diseño
- Dark theme: fondo `#0A0A0A` (dark-500)
- Fire orange `#FF6B35` (fire-500) para CTAs principales
- Electric blue `#1890FF` (electric-500) para accents
- Gold `#F59E0B` (gold-500) para highlights
- Futurista y moderno, mobile-first
- Animaciones con framer-motion

## Bitácora
Después de cada cambio significativo y prompt ingresado, actualizar `bigbros-app/bitacora.md` con los cambios realizados y prompts con hora y fecha.
