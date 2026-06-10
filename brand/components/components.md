# Harvi — Recetas de componentes

Snippets extraídos de la landing Harvi Agro (Astro + Tailwind v4). Clases Tailwind portables a cualquier stack con Tailwind. HEX mostrados literales para claridad; **en producción usar utilidades `harvi-*`** (`bg-harvi-green-lime` en vez de `bg-[#cbdf4a]`).

## CTA primario

Lima relleno, texto oscuro, hover escala + sombra.

```html
<a href="#" class="inline-flex items-center justify-center gap-2 rounded-2xl bg-[#cbdf4a] border border-[#cbdf4a] text-[#203143] font-bold px-8 py-4 shadow-md hover:scale-[1.03] hover:shadow-xl transition-all duration-300 ease-out">
  Empezar gratis
</a>
```

## CTA secundario

Gris claro, borde lima.

```html
<a href="#" class="inline-flex items-center justify-center gap-2 rounded-2xl bg-[#f7f7f7] border border-[#cbdf4a] text-[#203143] font-bold px-8 py-4 shadow-sm hover:scale-[1.02] hover:shadow-md transition-all duration-300 ease-out">
  Ver demo
</a>
```

## Navbar (fija, 72px)

```html
<header class="fixed top-0 inset-x-0 z-40 bg-white shadow-sm">
  <nav class="mx-auto max-w-6xl px-4 h-[72px] flex items-center justify-between">
    <a href="/" class="flex items-center gap-2">
      <img src="/brand/logo.png" alt="Marca" class="h-8 md:h-9 w-auto" />
    </a>
    <a href="#cta" class="inline-flex items-center rounded-2xl bg-[#cbdf4a] border border-[#cbdf4a] text-[#203143] text-sm font-bold px-5 py-2.5 md:px-6 md:py-3 shadow-md hover:scale-[1.03] hover:shadow-xl transition-all duration-300 ease-out">
      Probar
    </a>
  </nav>
</header>
```

Secciones bajo navbar fija: `scroll-mt-[72px]` en los anclas.

## Card / bloque elevado

```html
<div class="rounded-2xl border border-[#cbdf4a] bg-[#f7f7f7] shadow-md p-6 hover:scale-[1.02] hover:shadow-xl transition-all duration-300 ease-out">
  ...
</div>
```

## Medallón / avatar de icono

Círculo lima, icono oscuro, anillo blanco.

```html
<div class="h-10 w-10 rounded-full bg-[#cbdf4a] flex items-center justify-center text-[#203143] shadow-md ring-4 ring-white">
  <!-- <Icon name="map" /> Lucide, strokeWidth 2.25 -->
</div>
```

## Badge numerado de card (esquina)

```html
<div class="absolute -top-5 left-6 z-10 h-10 w-10 rounded-full bg-[#cbdf4a] text-[#203143] flex items-center justify-center text-lg font-extrabold shadow-md ring-4 ring-white">1</div>
```

## Input de formulario

```html
<label class="block text-sm font-medium text-[#203143]">Email</label>
<input class="mt-1 w-full rounded-2xl border border-[#d4d4d4] text-[#0f1a26] px-4 py-3 focus:ring-2 focus:ring-[#cbdf4a] focus:border-transparent outline-none" />
```

## Footer (verde oscuro)

Fondo `#103d20`, borde superior lima, texto blanco / `#c5daf3`. Tres bloques: logo (variante *claro*, sin chip), crédito y redes.

```html
<footer class="border-t-2 border-[#cbdf4a] bg-[#103d20]">
  <div class="mx-auto max-w-6xl px-4 py-8 flex flex-col md:flex-row items-center justify-between gap-4 text-sm text-white">
    <a href="https://harvi.digital" target="_blank" rel="noopener">
      <img src="/brand/Harvi-claro.png" alt="Harvi" class="h-8 w-auto" />
    </a>
    <p>Desarrollado por
      <a href="https://harvi.digital" target="_blank" rel="noopener"
         class="text-[#c5daf3] hover:text-white hover:underline underline-offset-2">Harvi Digital</a>
    </p>
    <div class="flex items-center gap-2">
      <span class="font-semibold">¡Seguinos!</span>
      <a href="https://www.instagram.com/harvi.digital" target="_blank" rel="noopener"
         aria-label="Instagram de Harvi: @harvi.digital" class="text-[#cbdf4a] hover:text-white"><!-- IG icon --></a>
      <a href="https://www.instagram.com/harvi.digital" target="_blank" rel="noopener"
         class="text-[#c5daf3] hover:text-white hover:underline underline-offset-2">@harvi.digital</a>
    </div>
  </div>
</footer>
```

- Redes: **"¡Seguinos!" + ícono IG + `@harvi.digital`** (todo enlaza a Instagram).
- Crédito: **"Desarrollado por [Harvi Digital](https://harvi.digital)"** con link. Sin ícono de "web" suelto.
- Disclaimer *"Harvi Digital es una marca comercial de Harvestech."*: **opcional**, solo web institucional / legal.

## FAB WhatsApp

```html
<a href="https://wa.me/549...?text=Hola" target="_blank" rel="noopener" aria-label="Escribinos por WhatsApp"
   class="fixed bottom-6 right-6 z-50 flex items-center justify-center h-[4.25rem] w-[4.25rem] rounded-full bg-[#cbdf4a] text-[#203143] shadow-xl ring-4 ring-white hover:scale-[1.05] transition-all duration-300 ease-out">
  <!-- <WhatsAppIcon size={32} /> -->
</a>
```

## Hero — atmósfera de esferas

Fondo degradado gris claro + esferas blur flotantes (decoración, `pointer-events-none`, `aria-hidden`).

```html
<section class="relative isolate overflow-hidden pt-[112px] md:pt-[128px] pb-20 md:pb-28"
         style="background: linear-gradient(180deg,#f7f7f7 0%,#fafafa 50%,#f3f3f3 100%);">
  <div aria-hidden="true" class="pointer-events-none absolute inset-0 -z-10">
    <div class="absolute -top-24 -left-16 w-[420px] h-[420px] rounded-full blur-3xl opacity-25 animate-float-slow"
         style="background: var(--harvi-sphere-lime-soft);"></div>
    <div class="absolute top-1/3 -right-24 w-[480px] h-[480px] rounded-full blur-3xl opacity-30 animate-float-medium"
         style="background: var(--harvi-sphere-celeste-soft);"></div>
    <div class="absolute bottom-0 left-1/4 w-[360px] h-[360px] rounded-full blur-3xl opacity-20 animate-float-drift"
         style="background: var(--harvi-sphere-green-soft);"></div>
  </div>
  <!-- contenido: max-w-6xl px-4 -->
</section>
```

Marco de imagen del hero: `.glass-light rounded-3xl p-3 shadow-xl` con `<img class="rounded-2xl">` adentro.

## Títulos / jerarquía tipográfica

- H1 hero: `font-extrabold text-balance leading-[1.08]` + `style="font-size: clamp(2rem,5.5vw,3.6rem)"`.
- H2 sección: `text-4xl md:text-5xl font-bold text-balance text-[#203143]`.
- Lead: `text-lg md:text-xl leading-relaxed text-balance text-[#203143]/85`.
- Eyebrow: `inline-block rounded-full bg-white/70 border border-[#cbdf4a]/50 px-4 py-1.5 text-xs font-bold uppercase tracking-wider`.

## Subrayado de énfasis (resaltado lima bajo palabra)

```html
<span class="relative inline-block">palabra
  <span class="absolute left-0 -bottom-1 h-2 w-full bg-[#cbdf4a]/60 -z-10 rounded"></span>
</span>
```

## Iconos (Lucide)

`strokeWidth` 2.25 por defecto, `size` 18 base. Envolver en un mapa nombre→componente para no importar todo el set. react-icons solo para logos de marca (Fa WhatsApp, Instagram).
