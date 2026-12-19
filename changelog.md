# Changelog

Todas las notas relevantes del proyecto **Garage Castly 1:64**.

## [Unreleased]
- Pendiente limpiar registros residuales de pruebas en `localStorage` antes del siguiente release.
- Pendiente aplicar `escapeHtml` en `renderCart()` para nombres y variantes de color.

## [0.3.0] - 2026-12-19
### Added
- Enlaces internos en el panel de vendedor hacia `calculadora-lotes.html` y `recibo.html`.
- Helpers de sanitización y validación (`escapeHtml`, `isSafeHttpUrl`, `isSafeImageSrc`, `isSafeHexColor`).
- Respaldo de portapapeles con `navigator.clipboard` y fallback.

### Fixed
- Eliminado bloque HTML pegado dentro de `renderDashboard()` que provocaba `SyntaxError` al cargar.
- Corregido orden de variables (`grid`, `list` y campos seguros por tarjeta) dentro de `renderCatalog()`.
- Eliminada función duplicada anidada dentro de `renderContactBar()`.

## [0.2.0] - 2026-12
### Added
- Dashboard de vendedor estilo DealDeck con KPIs, embudo, gráfica de anillos SVG, apartados e historial.
- Exportador de `index.html` y bloque JS para publicación en GitHub Pages.
- Descuento automático de `$5 MXN` por pieza al llevar 2 o más carritos.

## [0.1.0] - 2026-12
### Added
- Showroom inicial con SVG fallback, filtros, drawer de pedido y contacto por WhatsApp.
