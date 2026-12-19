---
description: Reglas obligatorias de diseño, responsive fluido (360px a 2560×1440/4K) y verificación para el Observatorio Startup Europeo (fenix.ninja).
---

# Reglas de Proyecto — Observatorio Startup Europeo (fenix.ninja)

## 1. Identidad visual estricta (`fenix.ninja`)
- **Paleta única:** `#0F0F0F` (fondo), `#F2F2F0` (texto principal), `rgba(242, 242, 240, 0.68)` (texto secundario) y **`#F25C1F`** (único color de acento naranja fénix).
- **Prohibido:** introducir otros colores de acento (azul, cian, verde, ámbar, rosa, morado) en CSS, HTML, SVGs o imágenes.
- **Tipografías:** `Ethnocentric` (títulos `h1–h3`), `Inter` (cuerpo), `JetBrains Mono` (botones, chips, KPIs, tablas, metadatos).
- **Cache-busting:** incrementar `?v=YYYYMMDDx` en `index.html` tras cada cambio en `css/styles.css` o `js/*.js`.

## 2. Sistema Responsive Fluido (`fenix-shell`, `360px` → `2560×1440` / 4K)
- **Contenedor fluido único:** `.container` / `.fenix-shell` con `max-width: min(1840px, 95vw)` y `overflow-x: clip` en `html, body`.
- **5 tramos de densidad:** `<=640px` (móvil), `641–1024px` (tablet), `1025–1599px` (FHD), `>=1600px` (QHD), `>=2200px` (4K/Ultrawide).
- **Header compacto (`<=64px`) + Drawer móvil/tablet (`<=1180px`)** con logo oficial `src/logo_unicorn-bg.png`.
- **Botones de navegación y filtros cuadrados:** `border-radius: 8px`.
- **SVGs y tablas legibles:** `min-width` legible en móvil dentro de `.svg-wrap` / `.table-wrap` con indicador `← desliza horizontalmente →`, pistas oscuras (`rgba(242,242,240,0.08)`).

## 3. Verificación obligatoria con Playwright
- Ejecutar `python3 scripts/audit_playwright.py` en **6 resoluciones**: `360×800`, `390×844`, `768×1024`, `1280×720`, `1920×1080`, `2560×1440`.
- Criterios: `0px` overflow horizontal, header sticky `<= 68px`, `0` SVGs ilegibles, `0` errores JS (`pageerror`).
