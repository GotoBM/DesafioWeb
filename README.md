# ⚡ Galería Pokémon

Galería web interactiva que consume la [PokéAPI](https://pokeapi.co) y permite explorar los Pokémon de todas las generaciones mediante tarjetas visuales.

## 🌐 Sitio publicado
👉 https://gotobm.github.io/DesafioWeb/

## 📋 Descripción
Proyecto desarrollado como parte del desafío Front End (TI3V31 · Unidad 1) del programa de Analista Programador de INACAP. El objetivo fue construir un sitio web responsivo que consume datos reales desde una API pública, aplicando HTML5 semántico, CSS3 y JavaScript moderno.

## ✨ Funcionalidades
- 🔍 **Buscador en vivo** — filtra pokémon por nombre mientras escribes
- 🌍 **Filtro por región** — carga los pokémon de cada generación (Kanto a Paldea)
- ❤️ **Favoritos** — marca pokémon como favoritos, se mantienen al cambiar de región
- 📄 **Modal de detalles** — muestra número, nombre, tipos y región al hacer clic en una tarjeta
- ➕ **Cargar más** — paginación para cargar pokémon más allá de la Gen 1
- 🌙 **Modo oscuro/claro** — toggle para cambiar el tema visual
- 📝 **Reseñas** — formulario que envía datos a JSONPlaceholder via POST
- 📱 **Responsivo** — menú hamburguesa en pantallas móviles

## 🛠️ Tecnologías
- HTML5 semántico y accesible
- CSS3 con Grid, Flexbox, variables y media queries
- JavaScript con `fetch` / `async-await` / `Promise.all`
- Git y GitHub Pages

## 📁 Estructura
```
DesafioWeb/
├── index.html
├── css/
│   └── estilos.css
└── js/
    └── app.js
```

## ▶️ Cómo ejecutarlo
No necesita instalación: abre `index.html` en el navegador o visita el sitio publicado. Requiere conexión a internet para consultar la PokéAPI.

## 🔌 APIs utilizadas
- **PokéAPI** — https://pokeapi.co — datos de pokémon (GET)
- **JSONPlaceholder** — https://jsonplaceholder.typicode.com — envío de reseñas (POST)

## 👤 Autor
**GotoBM** · [github.com/GotoBM](https://github.com/GotoBM)