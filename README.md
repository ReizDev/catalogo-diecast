# Garage Castly 1:64 — Catálogo & Showroom Diecast

Catálogo estático en GitHub Pages para piezas diecast 1:64 en blíster (Hot Wheels, Matchbox y modelos seleccionados), con carrito de pedido, descuento automático por lote (`-$5 MXN` c/u llevando 2+) y panel interno de operación.

## Estructura del repositorio

- `index.html` — Showroom principal, carrito/drawer de pedido, modo vendedor oculto y dashboard tipo DealDeck.
- `calculadora-lotes.html` — Calculadora de inversión, punto de equilibrio, ROI y semáforo de compra.
- `recibo.html` — Generador de tickets/recibos con folio, anticipos/apartados, resumen para WhatsApp y vista de impresión/PDF.
- `CHANGELOG.md` — Historial de cambios y releases.

## Modos de operación

- **Vista Cliente (por defecto):** Búsqueda, filtros por marca/disponibilidad/más buscados, disparadores de stock, pedido con descuento por lote y envío por WhatsApp.
- **Modo Vendedor:** 

## Persistencia y publicación

- Los cambios en el navegador se guardan en `localStorage` (`diecast_v3_*`).
- Para publicar cambios a clientes en GitHub Pages, exporta el `index.html` limpio desde el modal de exportación y haz commit en la rama principal.
