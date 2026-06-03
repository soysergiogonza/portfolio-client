# Quickstart: Design System

Esta guía documenta cómo los desarrolladores deben consumir el sistema de diseño en el repositorio.

## Requisitos
- Angular CLI
- Tailwind CSS configurado

## Uso de Variables Globales (Tokens)
En lugar de escribir colores hexadecimales manuales, utilizar las clases de utilidad provistas por Tailwind basadas en nuestra configuración:

```html
<!-- Mal: Uso hardcoded (Viola SC-004) -->
<div style="background-color: #121212; color: #f5f5f5;">...</div>
<div class="bg-[#121212] text-[#f5f5f5]">...</div>

<!-- Bien: Uso de tokens de diseño semánticos -->
<div class="bg-surface text-content">...</div>
```

## Componentes Disponibles
Los componentes base (botones fantasmas, tarjetas de proyectos) se encuentran en `src/app/shared/components/`. Deben ser importados en los módulos correspondientes o como componentes standalone.

Ejemplo de uso de un botón fantasma:
```html
<app-ghost-button label="Ver Proyecto" (onClick)="action()"></app-ghost-button>
```
