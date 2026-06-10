# harvi-core

> La fuente de verdad de Harvi Digital. Todo lo que define cómo se ve, 
> cómo se escribe y cómo opera la marca vive acá.

---

## ¿Qué es esto?

`harvi-core` es el repositorio central de Harvi Digital. Reúne el brand system,
los assets de marca, las plantillas de documentos, los prompts documentados y los
scripts de generación que usamos en el día a día.

Si alguien nuevo entra al equipo, este repo es el primer lugar que tiene que mirar.
Si algo cambia en la marca o en los procesos, este repo es donde se registra.

---

## Estructura

```
harvi-core/
│
├── brand/                  # Brand system completo
│   ├── tokens/             # Colores, tipografías, espaciado, radios
│   ├── components/         # Componentes UI reutilizables
│   ├── skills/             # Skills de diseño y escritura
│   └── assets/
│       ├── logos/          # Logos en todos los formatos (SVG, PNG, WebP)
│       └── favicon/
│
├── docs/                   # Documentación interna
│   ├── guia-de-marca.md    # Voz, tono, reglas de escritura
│   ├── voz-y-tono.md
│   └── onboarding.md       # Guía para nuevos integrantes
│
├── prompts/                # Prompts versionados por uso
│   ├── propuestas/
│   ├── documentos-cliente/
│   └── contenido/
│
├── templates/              # Plantillas listas para usar
│   ├── docx/               # Brief, propuesta, spec, contratos
│   ├── email/
│   └── social/             # Posts LinkedIn e Instagram
│
├── scripts/                # Scripts de generación automática
│   └── generate-proposal.js
│
└── clients/                # (opcional) Docs organizados por cliente
    └── san-vicente/
```

## Cómo usar este repo

**Para diseño y frontend:** los tokens y componentes de `brand/` son la referencia
canónica. No inventar valores fuera de ahí.

**Para documentos de cliente:** usar las plantillas de `templates/docx/` y los 
prompts de `prompts/propuestas/` como punto de partida.

**Para generar documentos automáticamente:** ver los scripts en `scripts/` y su 
documentación individual.

**Para onboarding:** empezar por `docs/onboarding.md`.

---

## Versionado

Usamos [Semantic Versioning](https://semver.org/lang/es/):

- `MAJOR` — cambio de identidad o sistema de diseño
- `MINOR` — nuevos componentes, plantillas o prompts
- `PATCH` — correcciones, ajustes menores

El historial de cambios relevantes se registra en `CHANGELOG.md`.

---

## Licencia

Uso interno de Harvestech S.A.S. / Harvi Digital. No distribuir sin autorización.