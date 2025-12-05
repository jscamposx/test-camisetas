# 👕 CustomTee - Plataforma de Personalización de Playeras

![Estado del Proyecto](https://img.shields.io/badge/Estado-En_Desarrollo-green?style=for-the-badge)
![Licencia](https://img.shields.io/badge/Licencia-MIT-blue?style=for-the-badge)
![Tech Stack](https://img.shields.io/badge/Stack-HTML5_|_Tailwind_CSS_|_JS-orange?style=for-the-badge)

**CustomTee** es una interfaz web moderna y responsiva diseñada para el comercio electrónico de ropa personalizada. Permite a los usuarios navegar por un catálogo de diseños, ver testimonios y, lo más importante, utilizar un editor interactivo para personalizar sus propias playeras.

![Vista Previa de la Aplicación](screen.png)

## ✨ Características Principales

Este proyecto cuenta con una interfaz de usuario pulida y funcionalidades clave para un e-commerce:

* **🎨 Editor Interactivo (`editor.html`):**
    * Selector de colores dinámico con 8 opciones vibrantes (Blanco, Negro, Rojo, Azul, Verde, Amarillo, Naranja, Morado).
    * Simulación de subida de imágenes desde el dispositivo.
    * Galería de diseños predeterminados seleccionables.
    * Calculadora visual de precios y selector de cantidad.
* **🌓 Soporte para Modo Oscuro:**
    * Implementación nativa utilizando las clases `dark:` de Tailwind CSS.
    * Adaptación automática de colores de fondo y texto para una experiencia visual cómoda.
* **📱 Diseño Totalmente Responsivo:**
    * Optimizado para móviles, tablets y escritorio utilizando `container-queries` y Grid Layouts.
    * Menú de navegación adaptable.
* **⚡ Rendimiento Optimizado:**
    * Uso de **Tailwind CSS via CDN** para una carga rápida y estilizado eficiente.
    * Tipografía moderna con **Plus Jakarta Sans** de Google Fonts.

## 🛠️ Tecnologías Utilizadas

* **HTML5 Semántico:** Estructura limpia y accesible.
* **Tailwind CSS:** Framework de utilidad para un diseño rápido y consistente.
    * *Configuración personalizada:* Paleta de colores extendida (`primary: #007BFF`, `background-dark: #101722`).
* **JavaScript (Vanilla):** Lógica ligera para la interacción de la interfaz.
* **Google Icons:** Iconografía nítida usando `Material Symbols Outlined`.

## 📂 Estructura del Proyecto

```bash
├── index.html      # Landing page (Hero, Catálogo, Testimonios)
├── editor.html     # Herramienta de personalización del producto
├── screen.png      # Captura de pantalla para el README
└── assets/         # (Carpeta sugerida para tus imágenes)
