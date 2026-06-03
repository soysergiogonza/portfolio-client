# Data Model: Perfil de Usuario y Localización (i18n)

Este documento define la estructura de datos para la información del perfil del Home estilo LinkedIn y cómo se gestiona la localización a través de la API.

## 1. Contratos de API (Endpoints Localizados)

La información dinámica del perfil se consumirá desde la API (servidor NestJS) enviando el código de idioma ISO de 2 letras como parámetro de ruta:

* **Endpoint:** `/api/profile/:lang`
  - `GET /api/profile/es` -> Retorna el perfil estructurado en Español.
  - `GET /api/profile/en` -> Retorna el perfil estructurado en Inglés.

---

## 2. Interfaces de TypeScript (Frontend & Backend)

Tanto el cliente Angular como el backend NestJS compartirán la estructura de la entidad `ProfileInfo` para pintar la información en el Home:

```typescript
export interface SocialLink {
  platform: string;  // Ej. "LinkedIn", "GitHub"
  url: string;
  icon: string;      // Identificador o clase del icono (sutil)
}

export interface WorkExperience {
  company: string;
  role: string;
  period: string;       // Ej. "2024 - Present" o "2024 - Presente"
  description: string;  // Descripción localizada de responsabilidades
}

export interface Education {
  institution: string;
  title: string;
  period: string;       // Ej. "2020 - 2024"
}

export interface ProfileInfo {
  name: string;
  title: string;        // Ej. "Desarrollador / Arquitecto Frontend"
  avatarUrl?: string;   // Imagen opcional de perfil sutil
  about: string;        // Pequeña descripción sobre mí
  skills: string[];     // Tags de tecnologías (ej. ["Angular", "TypeScript"])
  tools: string[];      // Herramientas que utilizo (ej. ["VS Code", "Git"])
  socialLinks: SocialLink[];
  experience: WorkExperience[];
  education: Education[];
}
```

