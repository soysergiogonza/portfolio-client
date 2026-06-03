# Especificación del Sistema de Diseño: Elegante & Minimalista

Este documento detalla las directrices visuales, tokens de diseño y el catálogo de componentes para el portafolio, así como el plan para su visualización interactiva.

---

## 🎨 1. Paleta de Colores Semánticos

El diseño está optimizado exclusivamente para **Modo Oscuro (Dark Mode)**, usando un contraste elegante y cuidando el espacio negativo.

| Token Semántico | Clase de Utilidad (Tailwind) | Color Hex sugerido | Propósito / Uso | Contraste (WCAG AA) |
| :--- | :--- | :--- | :--- | :--- |
| **`bg-background`** | `bg-background` | `#09090b` (Zinc 950) | Fondo profundo de toda la aplicación. | N/A (Fondo Base) |
| **`bg-surface`** | `bg-surface` | `#18181b` (Zinc 900) | Fondo sutil para tarjetas (LinkedIn layout) y elementos flotantes. | N/A |
| **`border-subtle`** | `border-subtle` | `#27272a` (Zinc 800) | Bordes muy finos (1px) para dividir secciones sin amontonar. | Cumple |
| **`text-primary`** | `text-primary` | `#fafafa` (Zinc 50) | Títulos principales e información de alta relevancia. | Alto contraste (>15:1) |
| **`text-muted`** | `text-muted` | `#a1a1aa` (Zinc 400) | Párrafos, descripciones secundarias y metadatos. | Accesible (>4.5:1) |
| **`color-accent`** | `text-accent` / `bg-accent` | `#3f3f46` o `#ffffff` | Color de interacción sutil (hover, focus activo). | Cumple |

---

## ✍️ 2. Tipografía y Jerarquía

* **Fuente Principal:** `Inter` o `Geist` (Geométrica, ultra legible, limpia).
* **Jerarquía Visual:**
  * **Nombre/Título Principal (H1):** `text-3xl` o `text-4xl` (`font-bold`, `tracking-tight`).
  * **Secciones del Perfil (H2):** `text-xl` (`font-semibold`, `text-primary`).
  * **Cargos/Instituciones (H3):** `text-md` (`font-medium`, `text-primary`).
  * **Párrafos de descripción:** `text-sm` o `text-base` (`text-muted`, interlineado generoso `leading-relaxed`).

---

## 🧱 3. Catálogo de Componentes Base

A nivel de código, crearemos componentes independientes y reutilizables en `src/app/shared/components/`:

### A. Button / Link (Botones Fantasma)
* **Estilo:** Bordes ultra finos, fondo transparente.
* **Hover:** Transición suave a un fondo gris sutil o cambio de contraste del texto.
* **Uso:** Descarga de CV, enlaces externos.

### B. Badge (Etiqueta de Skill o Tool)
* **Estilo:** Fondo gris sutil (`bg-surface`), texto pequeño en contraste medio, esquinas ligeramente redondeadas (`rounded-md`), sin bordes gruesos.

### C. Selector de Idioma (Language Toggle)
* **Estilo:** Texto minimalista (ej. `ES | EN`). 
* **Interactividad:** La opción activa resalta en `text-primary`, la inactiva en `text-muted`.

### D. Perfil LinkedIn Layout (Componente Estructurado)
* **Estilo:** Un contenedor principal con espaciado generoso que apila verticalmente las secciones del JSON recuperado del servidor (`About`, `Experience`, `Education`).

---

## 🏛️ 4. Visualización Interactiva (Showcase Interno)

Para validar todos estos componentes visualmente de forma aislada sin usar Storybook, implementaremos una **Ruta de Showcase**:

* **Ruta de desarrollo:** `/design-system`
* **Componente:** `DesignSystemShowcaseComponent` (Cargado perezosamente y visible únicamente en ambiente de desarrollo).
* **Contenido de la página de Showcase:**
  * Muestra de todos los colores del sistema con sus respectivas etiquetas.
  * Estados del Botón Fantasma (Normal, Hover, Focus, Disabled).
  * Variaciones de Badges.
  * Selector de idioma interactivo funcionando.
  * Render del Perfil de ejemplo con textos simulados en Español e Inglés.
