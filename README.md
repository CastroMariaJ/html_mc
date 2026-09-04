# 🎮 3D Character Card Experience - Leon S. Kennedy & Among Us

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Google Fonts](https://img.shields.io/badge/Google_Fonts-4285F4?style=for-the-badge&logo=google&logoColor=white)
![Status](https://img.shields.io/badge/Estado-Completado-brightgreen?style=for-the-badge)

**html_mc** es una aplicación web interactiva desarrollada con HTML5 y CSS3 avanzado que demuestra técnicas de maquetación 3D, animación en hover y efectos tipográficos neón. El diseño rinde homenaje a **Leon S. Kennedy** (Resident Evil) fusionado dinámicamente con estética visual de **Among Us**.

---

## 📑 Tabla de Contenidos
- [✨ Características Principales](#-características-principales)
- [🛠️ Tecnologías Utilizadas](#️-tecnologías-utilizadas)
- [📂 Estructura del Proyecto](#-estructura-del-proyecto)
- [🚀 Instalación y Uso](#-instalación-y-uso)
- [👤 Autoría](#-autoría)

---

## ✨ Características Principales

- 🎴 **Efecto de Tarjeta 3D al Posicionar el Cursor (Hover)**: Superposición multicapa de fondo, título y personaje recortado que se eleva suavemente en el eje Z.
- 💡 **Texto Neón Luminoso (`Glow Effect`)**: Efecto de iluminación de texto CSS para el nombre del personaje.
- 🎨 **Combinación de Tipografías**: Integración de Google Fonts (*Bodoni Moda*) para una estética estilizada y elegante.
- 📦 **Recursos Gráficos Transparentes**: Uso de imágenes PNG con canal alfa para lograr profundidad de capas impecable.

---

## 🛠️ Tecnologías Utilizadas

- **HTML5**: Estructura semántica de contenedores (`main`, `header`, `section`).
- **CSS3**: `perspective`, `transform: translateZ`, `transition`, sombras de texto (`text-shadow`) y Flexbox.
- **Google Fonts**: Fuente tipográfica *Bodoni Moda*.

---

## 📂 Estructura del Proyecto

```file-tree
repasodeldiahtnl/
├── index.html                      # Estructura principal de la tarjeta
├── styles.css                      # Estilos 3D, animaciones e iluminación
├── among_us_character_nobg.png     # Capa superior: personaje recortado
├── among_us_sin_fondo_v2.png       # Capa intermedia: logo/título
└── images 123.jpg                  # Capa de fondo/portada
```

---

## 🚀 Instalación y Uso

1. **Clonar el repositorio**:
   ```bash
   git clone https://github.com/CastroMariaJ/html_mc.git
   ```

2. **Ejecución local**:
   - Abre la carpeta del proyecto.
   - Haz doble clic en `index.html` o ábrelo desde VS Code mediante **Live Server** para interactuar con los efectos 3D al pasar el cursor sobre la tarjeta.

---

## 👤 Autoría

Desarrollado por **María Castro** ([@CastroMariaJ](https://github.com/CastroMariaJ)).
