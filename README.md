# DemoShop — Control (Vite + React + Tailwind)

Ecommerce simulado para tu tesis: catálogo (16 productos), ficha, carrito, pago y KPIs (impressions, view_product, add_to_cart, etc.).

## Ejecutar localmente

```bash
npm i
npm run dev
```

Abre el URL que te imprime Vite.

## Construir

```bash
npm run build
npm run preview
```

## Despliegue en Vercel

1. Sube este repo a GitHub.
2. En Vercel: **New Project** → importa el repo.
3. Ajustes (si Vercel no detecta automáticamente):
   - **Framework:** Vite
   - **Build Command:** `npm run build`
   - **Output Directory:** `dist`
4. Deploy.

## KPIs (CSV)

Botón “Exportar KPIs (CSV)” en el footer. Incluye columnas:
`timestamp_ms, iso_time, sessionId, type, path, productId, productName, gender, category, price, qty, cartValue, gridIndex, extra`

**CTR por posición (post-procesado)**: agrupa por `gridIndex` y usa `views/impressions` con eventos `view_product` vs `impression`.