# 🏋️ GymFit — TP1 Diagnóstico Frontend

> Página web estática de un gimnasio desarrollada con Astro como Trabajo Práctico Diagnóstico de la materia Frontend.

---

## 👤 Autoría

**Nombre completo:** Timoteo Czerwiak
**Curso:** 5to A TIC

---

## 🎯 Temática

Sitio web de un gimnasio ficticio llamado **GymFit**, con información de servicios, horarios de clases, clima en tiempo real y formulario de contacto.

---

## ✅ Ítems de la consigna que resuelve

### Requisitos mínimos
- [x] **1 página principal** — `src/pages/index.astro`
- [x] **Al menos 3 secciones** — Hero, Servicios, Horarios, Clima, Testimonios, Contacto
- [x] **Responsive básico** — Navbar con hamburguesa, CSS Grid con `auto-fit`, layouts adaptables en mobile
- [x] **Comportamiento con JavaScript** — filtro de horarios por día, formulario con validación, contador animado, cambio de tema

### Opcionales / Crédito extra
- [x] **Componentes reutilizables** — Navbar, Hero, Services, Schedule, WeatherWidget, Testimonials, Contact, Footer
- [x] **Animaciones** — entrada con `IntersectionObserver`, hover cards, contador animado, flechas animadas
- [x] **Fetch de API externa** — clima en tiempo real con [wttr.in](https://wttr.in) (sin API key)
- [x] **Dark mode** — toggle 🌙/☀️ en navbar con persistencia en `localStorage`
- [x] **Deploy** — [Ver sitio en Vercel/Netlify](#)

---

## 🛠️ Herramientas usadas

| Herramienta | Uso |
|---|---|
| [Astro](https://astro.build/) | Framework principal |
| HTML semántico | Estructura (`<main>`, `<section>`, `<article>`, `<nav>`, `<footer>`) |
| CSS custom properties | Variables de diseño, dark mode |
| JavaScript vanilla | Eventos DOM, fetch, IntersectionObserver, localStorage |
| Google Fonts | Bebas Neue (display) + Barlow (body) |
| [wttr.in](https://wttr.in) | API de clima gratuita y sin key |

---

## 🚀 Instrucciones para ejecutarlo

### Requisitos previos
- Node.js 18 o superior
- npm

### Pasos

```bash
# 1. Clonar el repositorio
git clone https://github.com/TU_USUARIO/gymfit-tp.git

# 2. Entrar a la carpeta
cd gymfit-tp

# 3. Instalar dependencias
npm install

# 4. Correr en modo desarrollo
npm run dev
```

El proyecto corre en **http://localhost:4321**

```bash
# Compilar para producción
npm run build

# Preview del build
npm run preview
```

---

## 📁 Estructura del proyecto

```
gymfit-tp/
├── src/
│   ├── components/
│   │   ├── Navbar.astro        # Navegación + dark mode + hamburguesa
│   │   ├── Hero.astro          # Sección principal con contador animado
│   │   ├── Services.astro      # Grid de servicios del gym
│   │   ├── Schedule.astro      # Horarios con filtro por día (JS)
│   │   ├── WeatherWidget.astro # Clima en tiempo real (fetch API)
│   │   ├── Testimonials.astro  # Opiniones de miembros
│   │   ├── Contact.astro       # Formulario con validación (JS)
│   │   └── Footer.astro        # Pie de página
│   ├── layouts/
│   │   └── Layout.astro        # Layout base con estilos globales
│   └── pages/
│       └── index.astro         # Página principal
├── public/
├── astro.config.mjs
├── package.json
└── README.md
```

---

## 🌐 Deploy

Sitio en producción: **[URL del deploy acá]**

Deployado en Vercel / Netlify conectando el repositorio de GitHub.
