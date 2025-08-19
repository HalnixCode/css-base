# 🛠️ CSS Base Starter Pack

Este repositorio contiene un archivo `base.css` que sirve como punto de partida para cualquier proyecto.  
Incluye **Modern Normalize** para asegurar consistencia entre navegadores, además de un conjunto de ajustes modernos y prácticos que facilitan el desarrollo.

---

## 🚀 ¿Qué es esto?

Los navegadores aplican estilos por defecto a los elementos HTML, lo cual puede generar diferencias visuales entre Chrome, Firefox, Safari o Edge.  
Este archivo **normaliza** esos estilos y añade una configuración básica para que siempre inicies tus proyectos con una base limpia y consistente.

---

## 📦 Contenido del `base.css`

1. **Modern Normalize**  
   Se importa desde CDN para estandarizar los estilos por defecto de los navegadores modernos.

2. **Ajustes universales**
   - `box-sizing: border-box;`
   - Elimina márgenes y paddings predeterminados.

3. **Body**
   - Fuente del sistema (`system-ui, sans-serif`).
   - `line-height: 1.5` para mejor legibilidad.
   - Color y fondo base.

4. **Multimedia**
   - Imágenes y videos son responsivos por defecto (`max-width: 100%`).

5. **Formularios**
   - Inputs y botones heredan tipografía.
   - Botones sin estilos molestos de navegador.

6. **Listas**
   - Elimina `list-style` y `padding` por defecto.

7. **Links**
   - Heredan color del texto.

---

## 📂 Estructura recomendada del proyecto

proyecto:
  - index.html
  - css:
      - base.css   # tu archivo base
      - style.css  # tus estilos personalizados
  - js:
      - script.js

---

## ⚡ Cómo usarlo

### 🔹 Opción 1: Usar el archivo local
1. Descarga o copia el archivo `base.css` dentro de tu proyecto.  
2. En tu `index.html`:

```html
<link rel="stylesheet" href="css/base.css">
<link rel="stylesheet" href="css/style.css">
```

### 🔹 Opción 2: Usar desde GitHub (Raw)

Si subes este repo a GitHub, puedes importar tu archivo base directamente:
```html
<link rel="stylesheet" href="https://raw.githubusercontent.com/TU-USUARIO/css-base/main/base.css">
```
#### ⚠️ Nota: el enlace de raw.githubusercontent.com funciona para proyectos personales, pero no es lo ideal en producción.

## 💡 Recomendación

1. Siempre carga base.css antes que tus propios estilos (style.css).
   Así, tus reglas personalizadas tienen prioridad.

2. Si usas un framework (como Tailwind o Bootstrap), probablemente no necesites este archivo, ya que ellos incluyen sus propios resets/            normalizadores.


## 👨‍💻 Autor

Hecho con 💙 por Tu HalnixCode