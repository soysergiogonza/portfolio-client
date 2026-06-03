# Feature Specification: Sistema de Diseño del Portafolio

**Feature Branch**: `001-design-system`

**Created**: 2026-05-26

**Status**: Draft

**Input**: User description: "🎨 Especificación: Sistema de Diseño del Portafolio (Elegante & Minimalista).

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Exploración Inmersiva y Sin Distracciones (Priority: P1)

Como visitante del portafolio, quiero visualizar el contenido en un entorno oscuro y minimalista para que la información y detalles destaquen sin distracciones visuales.

**Why this priority**: Es el objetivo principal del rediseño, establecer la estética base (Modo Oscuro exclusivo y minimalismo) afecta la percepción de todo el sitio.

**Independent Test**: Se puede verificar navegando por el sitio y validando que solo existe el modo oscuro, la paleta consta de grises oscuros o negros, y hay abundante espacio negativo.

**Acceptance Scenarios**:

1. **Given** un dispositivo o navegador configurado en "Modo Claro", **When** el usuario ingresa al portafolio, **Then** el sitio se renderiza en Modo Oscuro (no hay soporte para modo claro).
2. **Given** el portafolio cargado, **When** el usuario observa el diseño, **Then** los elementos utilizan el espacio negativo para separación en lugar de bordes pesados o sombras.

---

### User Story 2 - Visualización y Navegación del Home o Inicio (Priority: P1)

Como usuario interesado en el trabajo, quiero visualizar el contenido del home, destacando información del Desarrollador/Arquitecto en modo LinkedIn, teniendo secciones cómo una pequeña descripción mía (About/Sobre Mí), tags de tecnologías (Skills), herramientas que utilizo (Tools), enlaces a mis redes sociales (Social Links), trabajos (Work/Experience), estudios (Education), tal cual como normalmente se ve en un perfil de LinkedIn (solo que personalizado por mí).

**Why this priority**: Es la primera base del portafolio, que cualquiera llegue y sepa quién soy.

**Independent Test**: Se puede verificar yendo a la página de inicio, y viendo que la información sea la mía con la estructura parecida a LinkedIn.

**Acceptance Scenarios**:

1. **Given** la página de inicio, **When** el usuario ingresa al portafolio, **Then** visualiza la información de perfil en el orden: About, Skills, Tools, Social Links, Work/Experience y Education.

---

### User Story 3 - Soporte Multi-idioma (i18n) (Priority: P2)

Como visitante internacional o local, quiero poder alternar el idioma del portafolio entre Español e Inglés para comprender el contenido en mi idioma de preferencia.

**Why this priority**: Permite que el portafolio sea accesible y comprensible para reclutadores o clientes globales, extendiendo el alcance del perfil profesional.

**Independent Test**: Cambiar el selector de idioma y verificar que el texto cambie instantáneamente de español a inglés y viceversa.

**Acceptance Scenarios**:

1. **Given** un navegador con idioma preferente "Inglés", **When** el usuario entra al sitio, **Then** el sitio se renderiza en Inglés por defecto.
2. **Given** el sitio cargado en Español, **When** el usuario hace clic en el selector de idioma para cambiar a "English", **Then** el contenido textual cambia a Inglés sin necesidad de recargar toda la página.

### Edge Cases

- ¿Cómo se ven los componentes cuando el texto de perfil o la descripción es extremadamente largo? (Debe truncarse de forma elegante o envolverse usando el mismo interlineado generoso sin romper la grilla).
- ¿Qué ocurre si falla la carga de las fuentes personalizadas o iconos de redes sociales? (El sistema debe recurrir a fuentes del sistema legibles de bajo contraste y placeholders de texto en los iconos).
- ¿Qué ocurre si el usuario tiene configurado en su navegador un idioma no soportado (ej. Francés)? (El sistema debe usar por defecto el idioma Español como fallback).

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: El sistema DEBE proveer una tematización exclusiva en Modo Oscuro (Dark Mode Only), ignorando la preferencia del sistema operativo para modo claro.
- **FR-002**: La paleta de colores DEBE usar fondos profundos (negros o grises muy oscuros), textos en tonos claros de alto contraste y un único color de acento sutil.
- **FR-003**: La tipografía DEBE ser limpia y moderna (sans-serif geométrica o serif elegante), con interlineado generoso y jerarquía tipográfica estricta.
- **FR-004**: El layout del Home DEBE estructurar la información del desarrollador (About, Skills, Tools, Social Links, Work, Education) con un diseño minimalista mobile-first.
- **FR-005**: El contraste entre texto y fondos DEBE cumplir con estándares de accesibilidad WCAG.
- **FR-006**: Todos los elementos interactivos (enlaces de redes, botones de descarga, selector de idioma, etc.) DEBEN incluir estados de focus perceptibles para navegación por teclado.
- **FR-007**: Los enlaces y botones interactivos del perfil DEBEN usar estilos fantasma (ghost buttons) e incluir micro-interacciones suaves al estado *hover*.
- **FR-008**: La barra de navegación DEBE presentar enlaces de texto limpios en escritorio y colapsar a un ícono de líneas finas (hamburguesa) en dispositivos móviles.
- **FR-009**: El sistema DEBE soportar internacionalización (i18n) para alternar todo el contenido de la interfaz y la información del perfil entre Español e Inglés.
- **FR-010**: El sistema DEBE detectar el idioma preferido del navegador del usuario en la primera carga para establecer el idioma inicial de forma automática.

### Key Entities

- **ProfileInfo**: Entidad que agrupa toda la información de la página principal del portafolio (About, Skills, Tools, Social Links, Work/Experience, Education), con soporte para textos localizados.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Las herramientas de auditoría (ej. Lighthouse) reportan un puntaje de Accesibilidad de 100/100, verificando específicamente el contraste de colores y tamaños táctiles en el perfil.
- **SC-002**: El layout mantiene un margen y *padding* generoso consistente en todas las resoluciones, sin superposición de elementos desde 320px hasta monitores ultrawide.
- **SC-003**: Todas las micro-interacciones (hover en enlaces de redes sociales, selector de idioma y botones de navegación) ocurren a 60fps sin *jank*, manteniendo la percepción de sofisticación.
- **SC-004**: No existen valores de color *hardcoded* dispersos en los estilos; el 100% de los colores base, fondos y el color de acento utilizan variables globales de diseño (Tokens).
- **SC-005**: Al cambiar de idioma, el cambio de textos estáticos y dinámicos del perfil toma menos de 100ms y no genera parpadeo visual molesto (*layout shift*).

## Assumptions

- Se asumirá el uso de variables con Tailwind CSS para definir el sistema de colores y tipografías (Tokens de diseño).
- Las fuentes elegidas estarán optimizadas para rendimiento y legibilidad web (ej. a través de un servicio de fuentes rápido o auto-hospedadas).
- La interfaz no requiere soporte a navegadores obsoletos que no soporten Grid/Flexbox o variables CSS, permitiendo así crear la grilla fluida moderna solicitada.
- Se utilizará un sistema de i18n dinámico nativo de Angular (ej. Angular Localize o una solución reactiva ligera basada en Signals) para permitir cambios de idioma en caliente sin redirecciones pesadas.

