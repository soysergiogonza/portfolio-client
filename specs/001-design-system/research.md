# Phase 0: Research & Decision Log

## Tailwind CSS for Design Tokens
- **Decision**: Configurar Tailwind CSS para manejar los tokens de diseño (colores base oscuros, color de acento, tipografías geométricas/serif).
- **Rationale**: El usuario ha especificado el uso de variables con Tailwind CSS. Tailwind facilita la implementación de un sistema de diseño estricto a través de su archivo de configuración `tailwind.config.js`, permitiendo restringir los colores disponibles y evitar valores *hardcoded*.
- **Alternatives considered**: CSS Variables puras sin Tailwind (descartado por instrucción del usuario).

## Exclusive Dark Mode
- **Decision**: Modificar la configuración global para forzar colores oscuros (grises profundos y negros) como esquema por defecto sin variantes de `light` mode.
- **Rationale**: El requerimiento funcional FR-001 prohíbe explícitamente el soporte de modo claro.
- **Alternatives considered**: Uso de la clase `dark` condicional (descartado para reducir complejidad innecesaria, los colores base simplemente serán oscuros por defecto).

## Angular Integration
- **Decision**: Integrar y encapsular los componentes interactivos (Ghost buttons, Project Cards, Navbar) como componentes "Dumb/Presentacionales" de Angular en `src/app/shared/components`.
- **Rationale**: El entorno actual ejecuta un servidor de desarrollo Angular (`ng s`). Seguir la arquitectura de componentes de Angular asegura mantenibilidad.
