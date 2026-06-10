# Brand system — Harvi Digital

Fuente canónica de marca del ecosistema **Harvi Digital** (marca comercial de **Harvestech**). Aplicar en todo producto `.digital` para coherencia visual y verbal entre apps. Implementación de referencia: landing **Harvi Agro** (Astro 6 + Tailwind v4). Los HEX y la tipografía son el contrato; el framework es secundario.

## Estructura

```
brand/
├── tokens/        # tokens.css — colores, tipografías, espaciado, radios (fuente única)
├── components/    # components.md — recetas copy-paste de UI
├── skills/        # voz, tono y reglas de escritura
└── assets/
    ├── logos/     # logos en SVG, PNG, WebP
    └── favicon/   # Harvi-favicon.ico / .png
```

## Reglas no negociables

**Paleta (5 HEX):**

| Token | HEX | Uso |
|-------|-----|-----|
| `harvi-dark` | `#203143` | texto, títulos, iconos. **Sustituye al negro** (no usar `#000`). |
| `harvi-green-dark` | `#103d20` | **solo fondos** (footer) y hovers oscuros. |
| `harvi-green-lime` | `#cbdf4a` | acentos, CTAs primarios, bordes de card, medallones. |
| `harvi-blue-light` | `#c5daf3` | decoración suave, texto sobre verde oscuro. |
| `harvi-grey` | `#f7f7f7` | fondos de sección, CTAs secundarios, interior de cards. |

- **Tipografía:** Public Sans (pesos 400–800). Una sola familia. `text-balance` en títulos y leads.
- **Iconos:** Lucide, `strokeWidth` 2.25. react-icons solo para logos de marca (WhatsApp, Instagram).
- **Forma:** `rounded-2xl` en superficies grandes; sombras `shadow-sm` (nav) → `shadow-md` (card/btn) → `shadow-xl` (hover). Hover = escala sutil `scale-[1.02]`–`[1.05]` + sombra, `transition-all duration-300 ease-out`.
- **Layout:** contenedor `max-w-6xl`/`5xl`, `px-4`, ritmo vertical `py-20 md:py-28`. `scroll-mt-[72px]` bajo navbar fija de 72px.
- **Accesibilidad:** contraste suficiente, foco visible (anillo lima `ring-2 ring-[#cbdf4a]`), no comunicar solo por color, navegación por teclado.
- **Contraste sobre lima:** texto/iconos siempre `#203143`, nunca blanco (CTAs, switches, badges).

## Arquitectura de marca (no mezclar)

- **Harvestech** = legal, contractual, institucional (contratos, facturación, T&C).
- **Harvi Digital** = comercial, comunicación, producto (web, redes, UI).
- Aclaración *"Harvi Digital es una marca comercial de Harvestech."*: **opcional**, solo en la web institucional de Harvi / textos legales. No es obligatoria por producto.

## Cómo implementar

1. Copiar `tokens/tokens.css` al CSS global del proyecto. En Astro/Tailwind v4 pegar dentro de `@theme` + `:root`; en Next mapear a `theme.colors.harvi`.
2. `body { color: var(--harvi-dark); font-family: var(--font-sans); }` directo (no depender de que el framework genere una clase).
3. Cargar Public Sans (Google Fonts `<link>` o `next/font`).
4. Usar utilidades `harvi-*` / `var(--harvi-*)` — **nunca HEX literales sueltos** en componentes.
5. Tomar componentes de `components/components.md`. Validar voz con `skills/voz-y-tono.md`.

## Logos

- Isotipo siempre lima. Variantes: `Harvi-claro` (wordmark blanco, fondos oscuros), `Harvi-oscuro` (wordmark navy, fondos claros), `Harvi-iso-claro` (iso lima), `Harvi-iso-oscuro` (iso navy `#203143`).
- **Favicon:** `Harvi-favicon.ico` (64) y `Harvi-favicon-256.png` (256), navy. Fuente: `Harvi-iso-oscuro`. El iso lima casi no contrasta en pestañas claras.
- Sub-producto: patrón header **`<Producto>.digital · by Harvi`** + isotipo.
