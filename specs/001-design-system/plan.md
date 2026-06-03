# Implementation Plan: Sistema de Diseño del Portafolio

**Branch**: `001-design-system` | **Date**: 2026-05-26 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `specs/001-design-system/spec.md`

## Summary

Implementar un sistema de diseño estrictamente enfocado en la elegancia y el minimalismo bajo un entorno exclusivo de "Modo Oscuro". Utilizaremos Tailwind CSS para definir los tokens de diseño (colores, tipografía y espaciado), asegurando interacciones a 60fps, contraste accesible (WCAG) y un layout mobile-first generoso en espacio negativo.

## Technical Context

**Language/Version**: HTML, SCSS/CSS, TypeScript (Angular framework asumido por el entorno `ng s`)

**Primary Dependencies**: Tailwind CSS, Angular

**Storage**: N/A

**Testing**: Jasmine / Karma (o el framework de testing configurado en el proyecto Angular)

**Target Platform**: Navegadores Web Modernos

**Project Type**: Web Application (Portfolio Client)

**Performance Goals**: 60 fps en micro-interacciones, 100/100 en Accesibilidad (Lighthouse)

**Constraints**: Dark Mode exclusivo (sin soporte light mode), uso estricto de utilidades/variables de Tailwind.

**Scale/Scope**: UI Components & Layout Base para el portafolio.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

Dado que la constitución actual es una plantilla vacía y no contiene restricciones formales específicas para este repositorio, asumimos aprobación por defecto. El diseño respeta los principios estándar de desarrollo web moderno.

## Project Structure

### Documentation (this feature)

```text
specs/001-design-system/
├── plan.md              # This file
├── research.md          # Phase 0 output
├── design-system.md     # Especificación de colores, tipografía y catálogo
├── data-model.md        # Phase 1 output (API y paquete compartido)
├── quickstart.md        # Phase 1 output
└── tasks.md             # Phase 2 output (created by /speckit-tasks)
```

### Source Code (repository root)

```text
shared-types/            # Paquete compartido local de interfaces
├── package.json
└── src/
    └── index.ts

portfolio-client/
├── playwright.config.ts # Configuración de pruebas E2E con Playwright
├── e2e/                 # Carpeta de pruebas E2E
│   └── showcase.spec.ts # Prueba del sistema de diseño
├── src/
│   ├── styles.css       # Configuración de tokens de Tailwind CSS v4 (@theme)
│   └── app/
│       ├── core/        # Shell y Navbar global
│       ├── shared/      # Componentes (ghost-button, badge, language-toggle)
│       └── features/    # Páginas del sitio (Home y ruta /design-system)
```

**Structure Decision**: El proyecto utiliza Angular 21 + Tailwind CSS v4. Los tokens de diseño se definirán en `styles.css`. Se creará un componente Showcase cargado perezosamente en `/design-system` para validar la UI y se configurará Playwright en el cliente para validación automática.

## Complexity Tracking

> N/A (Sin violaciones a la constitución).

