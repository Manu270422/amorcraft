<div align="center">

# 💖 AmorCraft

https://manu270422.github.io/amorcraft/

### Creador Profesional de Detalles Románticos en HTML

*Una herramienta web que construyo para diseñar regalos digitales interactivos, autocontenidos y listos para enviar por WhatsApp.*

![Estado](https://img.shields.io/badge/estado-en%20producci%C3%B3n-success)
![Licencia](https://img.shields.io/badge/licencia-uso%20personal-blue)
![Hecho con](https://img.shields.io/badge/hecho%20con-HTML%20%7C%20CSS%20%7C%20JavaScript-orange)
![Sin dependencias](https://img.shields.io/badge/regalo%20final-100%25%20offline-ff69b4)

</div>

---

## 📌 Índice

- [Sobre el proyecto](#-sobre-el-proyecto)
- [El problema que resuelvo](#-el-problema-que-resuelvo)
- [Cómo funciona](#-cómo-funciona)
- [Características principales](#-características-principales)
- [Arquitectura técnica](#-arquitectura-técnica)
- [Stack tecnológico](#-stack-tecnológico)
- [Cómo usarlo](#-cómo-usarlo)
- [Decisiones de diseño que tomé](#-decisiones-de-diseño-que-tomé)
- [Privacidad y seguridad](#-privacidad-y-seguridad)
- [Roadmap](#-roadmap)
- [Sobre mí](#-sobre-mí)

---

## 🎯 Sobre el proyecto

**AmorCraft** es una aplicación web de una sola página que desarrollé para crear regalos románticos digitales de forma rápida, visual y sin escribir una línea de código.

La idea es sencilla pero poderosa: cualquier persona puede entrar a mi herramienta, llenar un formulario con los datos de su pareja (nombres, fotos, una canción, una carta), y al final descargar un **único archivo `.html`** que contiene absolutamente todo dentro: el diseño, las animaciones, las fotos y la música. Ese archivo se puede enviar tal cual por WhatsApp como documento, y la pareja lo abre en su celular para ver un detalle interactivo completo.

Este proyecto nació dentro de mi marca personal **"El Mundo de Manu"**, con la que construyo y vendo proyectos interactivos premium para ocasiones especiales como aniversarios y San Valentín.

---

## 🧩 El problema que resuelvo

Cuando alguien quiere regalar un detalle digital romántico, normalmente se encuentra con tres obstáculos:

1. **No sabe programar.** Hacer una página interactiva con animaciones requiere conocimientos técnicos que la mayoría no tiene.
2. **Las páginas dependen de internet.** La mayoría de soluciones necesitan un servidor o conexión activa para mostrar las imágenes y reproducir la música, lo que falla en zonas con mala señal.
3. **Compartir es complicado.** Enviar un proyecto web suele implicar links que caducan, hosting de pago o archivos sueltos que se pierden.

**AmorCraft resuelve los tres a la vez:** automatiza el diseño con un constructor visual, empaqueta todo en un solo archivo sin dependencias externas, y genera un documento que viaja completo por WhatsApp y funciona incluso sin conexión a internet.

---

## ⚙️ Cómo funciona

El proyecto tiene **dos capas bien diferenciadas** que conviven en el mismo `index.html`:

```
┌─────────────────────────────────────────────────────────┐
│  CAPA 1: EL PANEL CONSTRUCTOR (lo que uso yo)           │
│  ───────────────────────────────────────────────────    │
│  • Formulario de personalización en tiempo real         │
│  • Vista previa en vivo dentro de un mockup de celular  │
│  • Compresión automática de imágenes con Canvas         │
│  • Conversión de archivos a Base64                      │
└─────────────────────────────────────────────────────────┘
                          │
                          │  genera dinámicamente
                          ▼
┌─────────────────────────────────────────────────────────┐
│  CAPA 2: EL REGALO FINAL (lo que recibe la pareja)      │
│  ───────────────────────────────────────────────────    │
│  • Archivo .html 100% autocontenido y offline           │
│  • Fotos y música incrustadas en el propio código       │
│  • Iconos en SVG nativo, sin librerías externas         │
│  • Animaciones, contador, reproductor y mini-juego      │
└─────────────────────────────────────────────────────────┘
```

La clave técnica está en la función `generateHTMLContent()`: toma los datos del formulario y **construye, como texto, un documento HTML completo y nuevo**. Ese documento se inyecta en un `<iframe>` para la vista previa, y cuando el usuario lo descarga, se empaqueta en un `Blob` y se entrega como archivo físico.

---

## ✨ Características principales

### Para quien diseña el regalo (el panel)

- **🎨 Cuatro temas visuales** prediseñados: *Amor Clásico*, *Pastel Lindo*, *Noche Estrellada* y *Esmeralda & Oro*, cada uno con su propia paleta de colores, degradados y tipografías.
- **👀 Vista previa en vivo** renderizada dentro de una maqueta realista de celular, que se actualiza en cada pulsación de tecla.
- **🗜️ Autocompresión de imágenes:** cada foto cargada se redimensiona con la API de Canvas a un máximo de 600px y se reexporta como JPEG al 65% de calidad, manteniendo la proporción original. Esto reduce drásticamente el peso del archivo final.
- **📦 Exportación de un clic:** genera y descarga el regalo terminado sin intervención del usuario.

### Para quien recibe el regalo

- **⏱️ Contador de tiempo dinámico** que muestra días, horas, minutos y segundos transcurridos desde la fecha de aniversario, actualizado cada segundo.
- **💿 Reproductor de música tipo vinilo** con disco giratorio animado, control de play/pausa y barra de progreso interactiva.
- **🖼️ Galería de fotos estilo Polaroid** con rotaciones sutiles para un acabado natural y artesanal.
- **💌 Carta de amor personalizada** con respeto de saltos de línea y formato.
- **🎮 Mini-juego interactivo:** una pregunta especial donde el botón "No" se mueve de forma aleatoria para que sea imposible presionarlo, y al decir "Sí" se dispara una lluvia de corazones.
- **❤️ Fondo animado** con corazones flotantes dibujados en tiempo real sobre un `<canvas>`.

---

## 🏗️ Arquitectura técnica

Este proyecto sigue un patrón que me gusta llamar **"generador de documentos autocontenidos"**: una aplicación que no es el producto final, sino una fábrica que produce productos finales independientes.

### Flujo de datos

```
Usuario llena el formulario
        │
        ▼
getFormValues()  ──►  recoge y valida cada campo
        │
        ▼
handlePhotoUpload()  ──►  FileReader → Image → Canvas → Base64 comprimido
handleAudioUpload()  ──►  FileReader → Base64
        │
        ▼
generateHTMLContent(data)  ──►  ensambla el documento HTML completo como string
        │
        ├──►  updatePreview()           → inyecta en <iframe> (vista previa)
        │
        └──►  generateAndDownloadHTML() → Blob → descarga física del .html
```

### Decisiones de arquitectura destacadas

- **Aislamiento mediante `<iframe>` con `sandbox`:** la vista previa se renderiza en un iframe con el atributo `sandbox="allow-scripts"`, lo que aísla el código del regalo del panel y evita conflictos de estilos o scripts.
- **Escapado de entrada de usuario:** implementé una función `escapeHTML()` que sanitiza todos los textos antes de inyectarlos en el documento generado, evitando que comillas o caracteres especiales rompan la estructura HTML.
- **Doble cierre de scripts controlado:** como el documento generado contiene su propio `<script>`, escapo la etiqueta de cierre interna como `<\/script>` para que el navegador no cierre prematuramente el script del panel.
- **Cero dependencias en el producto final:** el panel usa CDNs por comodidad de desarrollo, pero el regalo generado **no carga ninguna librería externa**. Todos los iconos están reescritos como SVG nativo embebido.

---

## 🛠️ Stack tecnológico

| Tecnología | Uso en el proyecto |
|------------|--------------------|
| **HTML5** | Estructura del panel y plantilla del regalo generado |
| **CSS3** | Estilos, animaciones (`@keyframes`), degradados y diseño responsivo |
| **JavaScript (Vanilla)** | Toda la lógica: sin frameworks, sin build, sin dependencias de runtime |
| **Canvas API** | Compresión de imágenes y animación de corazones del fondo |
| **FileReader API** | Lectura de fotos y audio cargados por el usuario |
| **Blob API + Object URL** | Generación y descarga del archivo final |
| **Tailwind CSS (CDN)** | Estilizado rápido **únicamente del panel constructor** |
| **Font Awesome (CDN)** | Iconografía **únicamente del panel constructor** |
| **Google Fonts** | Tipografías *Dancing Script*, *Playfair Display* y *Plus Jakarta Sans* |

> **Nota técnica:** elegí JavaScript puro a propósito. Un proyecto cuyo objetivo es producir archivos ligeros y portables no debería arrastrar el peso de un framework. Mantener el stack mínimo es una decisión de ingeniería, no una limitación.

---

## 🚀 Cómo usarlo

### Opción A — Usar la herramienta directamente

1. Abro el archivo `index.html` en cualquier navegador moderno (Chrome, Edge, Firefox, Safari).
2. Elijo un tema visual.
3. Completo los nombres, el título, la fecha de aniversario y la carta.
4. Cargo entre 3 y 5 fotos y, opcionalmente, una canción en formato MP3.
5. Escribo la pregunta del mini-juego.
6. Reviso el resultado en la vista previa en vivo.
7. Presiono **"Descargar Detalle Romántico (.html)"**.
8. El archivo descargado se envía por WhatsApp como documento.

### Opción B — Publicarlo en línea

El proyecto es un sitio estático, así que se despliega sin configuración en:

- **Netlify** — arrastrar el `index.html` a `app.netlify.com/drop`.
- **GitHub Pages** — activar Pages sobre la rama principal del repositorio.
- **Vercel** — importar el repositorio directamente.

No requiere backend, base de datos ni proceso de build.

---

## 🧠 Decisiones de diseño que tomé

A lo largo del desarrollo enfrenté varios retos técnicos. Documento aquí los más importantes porque reflejan el razonamiento detrás del código:

| Reto | Solución que implementé |
|------|--------------------------|
| El regalo no puede depender de internet | Incrusté fotos y audio como Base64, y reescribí todos los iconos como SVG nativo dentro del propio HTML |
| Las fotos de los usuarios pueden pesar varios MB | Compresión automática con Canvas: redimensionado a 600px máx. + reexportación JPEG al 65% |
| Inyectar texto del usuario podía romper el HTML | Función `escapeHTML()` que sanitiza comillas y caracteres especiales |
| Una imagen rota arruinaría la experiencia | Manejador `onerror` con un corazón SVG de respaldo en Base64, a prueba de fallos |
| El `<script>` interno cerraba el script del panel | Escapado controlado de la etiqueta de cierre como `<\/script>` |
| La advertencia de Tailwind en consola se veía poco profesional | Filtro selectivo que silencia *solo* ese aviso sin afectar otros mensajes de depuración |

---

## 🔒 Privacidad y seguridad

Diseñé AmorCraft con un principio claro: **los datos del usuario nunca salen de su dispositivo.**

- Todo el procesamiento (lectura de archivos, compresión, generación del HTML) ocurre **localmente en el navegador**.
- No hay servidor, no hay base de datos, no hay subida de archivos a la nube.
- Las fotos y la música se procesan en memoria y se incrustan directamente en el archivo descargado.
- El usuario tiene control total sobre el archivo final y decide a quién y cómo enviarlo.

---

## 🗺️ Roadmap

Funcionalidades que tengo en mente para próximas versiones:

- [ ] Sistema de acceso controlado para distribución comercial
- [ ] Incrustación opcional de tipografías para un regalo 100% offline (sin depender de Google Fonts)
- [ ] Nuevos temas visuales estacionales (Navidad, cumpleaños)
- [ ] Plantillas alternativas de estructura, no solo de color
- [ ] Soporte para video corto incrustado
- [ ] Modo de previsualización en tablet y escritorio

---

## 👨‍💻 Sobre mí

Soy estudiante de Ingeniería Informática en el Instituto Universitario de la Paz UNIPAZ y a su vez soy estudiante del programa **Análisis y Desarrollo de Software (ADSO)** del **SENA** y desarrollador independiente detrás de la marca **El Mundo de Manu**, donde diseño y vendo proyectos web interactivos premium.

AmorCraft representa la unión de mis dos mundos: la formación técnica formal y la aplicación real de esos conocimientos en un producto que resuelve un problema concreto y genera valor.

---

<div align="center">

### Hecho con 💖 y código limpio.

*Si este proyecto te parece interesante, una ⭐ siempre se agradece.*

</div>
