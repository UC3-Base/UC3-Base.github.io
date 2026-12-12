# 🚀 Web Oficial UC3-BASE

Plataforma web oficial de **UC3-BASE**, la asociación de estudiantes de ingeniería espacial, cohetería y radiofrecuencia de la Universidad Carlos III de Madrid (Campus de Leganés).

Este repositorio contiene el código fuente del sitio web, diseñado con una estética "Dark Future / Space Engineering" y optimizado para ser responsivo e interactivo.

---

## 🛠️ Últimas Actualizaciones (Changelog)

### 1. Nueva Página de Equipo ("Mission Control") 👨‍🚀
Hemos transformado la lista estática en un panel de mando interactivo dividido por especialidades:
* **División Lógica:** Separación en dos grandes bloques: **Modulación** (Software/SDR) y **Estación** (Hardware/Antenas).
* **Animaciones CSS:**
    * *Modulación:* Ecualizador de barras dinámico.
    * *Estación:* Radar de pulso expansivo.
* **Carrusel de Miembros:** Slider horizontal con flechas de navegación personalizadas (JavaScript + CSS Scroll Snap).
* **Tarjetas Interactivas:**
    * Efecto *Hover* que revela descripción técnica y stack tecnológico.
    * **Botón de Correo "Píldora":** Al hacer clic, se expande suavemente para mostrar la dirección de email.
* **Modo Ultra-Compacto (Móvil):** Rediseño total para pantallas pequeñas (tarjetas de 220px de altura) para evitar scroll excesivo.

### 2. Página de Proyectos Técnica 🛰️
Nuevo diseño orientado a la documentación técnica sin saturar visualmente:
* **Layout Bipartito:** Imagen destacada a la izquierda + Información técnica a la derecha.
* **Sistema de Acordeón:** Desplegables interactivos ("¿Qué buscamos?", "Especificaciones") para mantener la limpieza visual y revelar datos al hacer clic.
* **Status Tags:** Etiquetas visuales para el estado del proyecto ("En Construcción", "Fase de Diseño").

### 3. Footer Profesional & UX 👣
* **Logos Unificados:** Fusión visual del logo de la asociación y la UC3M con ajuste de márgenes negativos para cohesión de marca.
* **Contactos UI:** Los enlaces (Maps, Mail, LinkedIn) ya no parecen hipervínculos antiguos. Ahora son elementos de interfaz gris/blanco con iconos en burbujas.
* **Redes Sociales:** Botones con gradientes específicos (Instagram, GitHub, LinkedIn).

---

## 📂 Estructura del Proyecto

```text
/
├── index.html          # Portada (Hero, Resumen, CTA) + datos estructurados (JSON-LD)
├── 404.html            # Página de error para rutas que no existen
├── robots.txt          # Indica a los buscadores dónde está el sitemap
├── sitemap.xml         # Lista de páginas para Google (actualizar <lastmod> al cambiar contenido)
├── css/
│   └── style.css       # Hoja de estilos global (se enlaza como style.css?v=N)
├── img/
│   ├── logo-512.png             # Logo optimizado (cabecera y pie)
│   ├── favicon-48.png / favicon-192.png / apple-touch-icon.png
│   ├── og-image.png             # Imagen al compartir en redes (1200x630)
│   ├── planeta-1920.jpg         # Fondo de cabeceras
│   └── (fotos de miembros, proyectos y logos de colaboradores)
└── pages/
    ├── equipo.html     # Panel de miembros (Sliders + Animaciones)
    ├── proyectos.html  # Fichas técnicas con acordeones
    └── contacto.html   # Formulario de unión (FormSubmit vía AJAX con mensaje de confirmación)
```

## 🔧 Mantenimiento

* **Cambios en `css/style.css`:** subir el número de versión `?v=N` en las cuatro páginas para que los navegadores no usen la copia antigua.
* **Imágenes nuevas:** redimensionarlas al tamaño en que se muestran antes de subirlas (las fotos de miembros, máx. ~400 px).
* **Originales a alta resolución:** se guardan en `_originales/` (excluida de Git, no se publica).
