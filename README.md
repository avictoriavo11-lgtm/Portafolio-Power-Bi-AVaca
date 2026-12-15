# Portafolio plantilla – Analítica & Power BI

¡Hola mis estimados!

Este archivo es una **plantilla de portafolio**. La idea no es solo usarla para la clase. La idea es que la conviertas en portafolio profesional, algo que puedas compartir con futuros empleadores cuando busques trabajo o prácticas. No necesitas saber mucho de código. Solo tienes que abrir el archivo, buscar los lugares marcados y cambiar el texto.

---

## ¿Para qué sirve esta plantilla?

Vas a transformar esta versión genérica en **tu portafolio personal**.  
Al final tendrás una página web que muestra:

1. Quién eres (nombre, título y una foto)
2. Tu educación y cursos
3. Tus habilidades técnicas
4. Tus proyectos de Power BI y Excel (con capturas y enlaces)
5. Cómo contactarte

Aunque esta plantilla es para todos ustedes puedan usarla y obtener su nota al final del curso, aquí es el punto de partida.  
Después puedes seguir mejorándola, agregar más proyectos, cambiar textos, subir mejores capturas, activar secciones nuevas… hasta que se convierta en el portafolio que uses de verdad cuando salgas a buscar oportunidades laborales.

---

## Antes de empezar (muy importante)

1. **Abre el archivo `index.html`**  
   - Puedes abrirlo con el Bloc de notas, VS Code, o cualquier editor de texto, GUI o IDEs.  
   - También puedes abrirlo en el navegador (Chrome, Edge, Firefox) para ver cómo se ve.

2. **Busca los comentarios que dicen `<!-- CAMBIAR: ... -->`**  
   Esos comentarios son como letreritos que te dicen exactamente qué tienes que modificar.  
   **No borres el comentario** si no quieres; solo cambia el texto que está cerca de él.

3. **Guarda el archivo** cada vez que hagas un cambio y vuelve a abrirlo en el navegador para ver el resultado.

---

### 1. Tu nombre, título y descripción corta

Busca esta sección cerca del inicio del archivo (se llama **Hero**):

```html
<!-- CAMBIAR: Nombre completo -->
<h1>Ana Victoria Vaca</h1>

<!-- CAMBIAR: Título profesional -->
<p class="subtitle">Título profesional</p>

<!-- CAMBIAR: Descripción corta -->
<p>
  Aquí ustedes deben escribir un descripción corta sobre ustedes y so perfil profesional.
</p>
```

**Qué hacer:**
- Cambia `John Doe` por tu nombre completo.
- Cambia `Título profesional` por algo como: `Analista de Datos | Power BI` o `Estudiante de Analítica`.
- Escribe 2 o 3 oraciones sobre ti. Ejemplo:
  > Me apasiona transformar datos en decisiones claras. Durante el curso de Analítica y Power BI construí dashboards reales orientados a negocio.

---

### 2. Tu foto de perfil

Busca esto:

```html
<!-- CAMBIAR: Foto profesional -->
<div class="hero-photo-placeholder" aria-label="Foto de perfil pendiente">
  Pon una foto profesional aquí
</div>
```

**Qué hacer:**

1. Guarda una foto tuya (preferible formal o semi-formal) en una carpeta llamada, por ejemplo, `imagenes`.
2. Reemplaza todo ese bloque por algo así:

```html
<img 
  src="imagenes/mi-foto.jpg" 
  alt="Foto de [Tu Nombre]" 
  class="hero-photo"
/>
```

**Importante:**
- El nombre del archivo (`mi-foto.jpg`) debe coincidir exactamente con el nombre real de tu imagen.
- Si la foto no aparece, revisa que la ruta sea correcta y que el archivo esté en la carpeta `imagenes`.

---

### 3. Educación (cursos y certificaciones)

Ve a la sección que dice **Educación**.  
Ahí verás unos desplegables (los que se abren y cierran) con títulos como:

- Power BI
- Excel
- Otros

**Qué hacer:**
- Cambia los títulos de los desplegables si quieres (por ejemplo: “Cursos de Power BI”, “Excel avanzado”, “SQL y Python”).
- Dentro de cada lista (`<ul class="course-list">`) pon **tus** cursos reales.
- Cambia los links para que envíen realmente a tus ccertificados y se puedan verificar.  
  Ejemplo:

```html
<li><a href="https://example.com/power-bi-fundamentals" target="_blank">Excel Basic</a></li>
<li><a href="https://example.com/excel-data-analysis" target="_blank">Excel for Data Analysis</a></li>
<li><a href="https://example.com/sql-business-intelligence" target="_blank">SQL for Business Intelligence</a></li>
<li><a href="https://example.com/python-analytics" target="_blank">Python for Analytics</a></li>
<li><a href="https://example.com/data-visualization-dashboard-design" target="_blank">Data Visualization and Dashboard Design</a></li>
```

Puedes agregar más `<li>...</li>` o borrar los que no uses.

---

### 4. Habilidades técnicas

En la sección **Habilidades técnicas** verás tarjetas como estas:

- Power BI
- DAX
- Power Query
- Modelado de datos
- Visualización
- Excel
- SQL
- Power BI Service

**Qué hacer:**
- Deja las que sí tienes como habilidad.
- Borra las que no uses (borra todo el bloque `<div class="skill-card">...</div>` de esa habilidad).
- Si quieres agregar una nueva, copia una tarjeta completa y cambia el ícono, el nombre y el nivel.

Ejemplo de una tarjeta:

```html
<div class="skill-card">
  <div class="skill-icon">📊</div>
  <h4>Power BI</h4>
  <p class="skill-level">Desktop & Service</p>
</div>
```
> Esta sección no es estrictamente necesario para que sea presentada en el portafolio de clase.
---

### 5. Proyectos

Los proyectos están organizados por **categorías**:

- **Proyectos de Power BI**
- **Proyectos de Excel**

Dentro de cada categoría hay **pestañas** (Proyecto 1, Proyecto 2, etc.).  
Al hacer clic en una pestaña se muestra ese proyecto.

#### A. Cambiar el nombre de las pestañas

Busca los botones que dicen `Proyecto 1`, `Proyecto 2`, etc.  
Cámbialos por nombres cortos y claros, por ejemplo:

- Análisis de Ventas
- Dashboard de RR.HH.
- Campañas Digitales

#### B. Cambiar el contenido de cada proyecto

Dentro de cada proyecto encontrarás:

1. **Título del proyecto**  
   Ejemplo: `Análisis de Ventas Retail 2024`

2. **Etiquetas (tags)**  
   Ejemplo: Power BI, DAX, Power Query, Modelado

3. **Descripción corta**  
   Explica de qué se trata el proyecto en 2-4 oraciones.

4. **Insights / logros**  
   Lista de 2-4 puntos con lo más importante que lograste o encontraste.

5. **Capturas de pantalla**  
   Aquí es donde van las imágenes de tu dashboard.

6. **Botones**  
   - “Ver Dashboard Interactivo” → enlace de Publish to Web  
   - “Descargar .pbix” → enlace para bajar el archivo

#### C. Cómo poner las capturas de pantalla

1. Toma capturas de tu dashboard (vistas importantes).
2. Guárdalas en la carpeta `imagenes` (o la que prefieras).
3. Reemplaza el contenido de cada `div.img` así:

**Antes (placeholder):**
```html

<div class="screenshot" onclick="openLightbox(this)">
  <img alt="Vista general del dashboard de ventas" />
  <span>Captura 1 – Vista general</span>
</div>
```

**Después (con tu imagen):**
```html
<div class="screenshot" onclick="openLightbox(this)">
  <img src="imagenes/ventas-vista-general.jpg" alt="Vista general del dashboard de ventas">
</div>
```

Haz lo mismo con las otras capturas de los proyectos.

#### D. Cómo poner el enlace del Dashboard Interactivo (Publish to Web)

1. En Power BI Service, publica tu reporte con **Publish to Web**.
2. Copia el enlace que te da (empieza con `https://app.powerbi.com/view?r=...`).
3. Pégalo en el atributo `href` del botón:

```html
<a href="https://app.powerbi.com/view?r=TU_CODIGO_AQUI" 
   target="_blank" 
   rel="noopener noreferrer" 
   class="btn btn-primary">
  Ver Dashboard Interactivo
</a>
```

#### E. Botón de descargar el archivo .pbix

Sube tu archivo `.pbix` a OneDrive, Google Drive o Dropbox.  
Copia el enlace de descarga y pégalo en el botón:

```html
<!-- CAMBIAR: Link de descarga del archivo .pbix -->
<a href="https://drive.google.com/tu-enlace-aqui" class="btn btn-outline">Descargar .pbix</a>
```

Cuando alguien vea tu portafolio, podrá entrar al dashboard, explorarlo y, si quiere, descargar el archivo original. Eso genera mucha más confianza que solo decir “sé usar Power BI”. 

> Como sugerencia, les recomiendo que si añaden una sección de proyecto para Python, suban los archivos .py o .ipynb a las misma carpeta raíz donde esta su repositorio.

> TODA ESTA SECCIÓN ES SUUUUUPER IMPORTANTE PORQUE ES LO QUE NOSOTROS BUSCAMOS CALIFICAR.

---

### 6. Contacto

Al final del archivo busca la sección **Contacto**.

Cambia:

- Tu **email**
- Tu enlace de **LinkedIn**
- Tu **ubicación** (ciudad y país)

Ejemplo:

```html
<a href="mailto:tu.correo@email.com">tu.correo@email.com</a>
```

y

```html
<a href="https://linkedin.com/in/tu-usuario" target="_blank">linkedin.com/in/tu-usuario</a>
```

Asegúrate de que el correo y el LinkedIn estén bien escritos y actualizados.

---

### 7. Pie de página (footer)

Cambia el nombre que aparece al final:

```html
<p>© 2026 John Doe · Portafolio de Analista de Datos</p>
```

Pon tu nombre real.

---

## Estructura actual de la plantilla

Así está organizada la página (de arriba hacia abajo):

| Sección          | Qué contiene                                      |
|------------------|---------------------------------------------------|
| **Hero**         | Nombre, título, descripción corta y foto          |
| **Educación**    | Cursos y certificaciones (con desplegables)       |
| **Habilidades**  | Tarjetas de herramientas que dominas              |
| **Proyectos**    | Power BI y Excel (con pestañas y capturas)        |
| **Contacto**     | Email, LinkedIn y ubicación                       |
| **Footer**       | Copyright y crédito                               |

> Nota: La sección “Sobre mí” está comentada (no se ve). Si más adelante quieres activarla, se puede descomentar fácilmente.

---

## Nota muy importante sobre Publish to Web

Los enlaces de **Publish to Web** dependen de la cuenta con la que los publicaste.

En el futuro cuando la licencia de estudiante (o cambias de cuenta), es mas que posible que esos enlaces dejen de funcionar.

Por eso te recomiendo hacer **tres cosas**:

1. Dejar el botón **“Ver Dashboard Interactivo”**.
2. Incluir también el botón **“Descargar .pbix”** como respaldo.
3. Tener **buenas capturas de pantalla** (siempre se ven, aunque el enlace deje de funcionar).
4. Cuando tu licencia se acabe porque te conviertes en alumni, subir tu mismo los .pbix y cambiar los links en tu portafolio.

Así tu portafolio sigue siendo útil aunque el enlace público se caiga.  
Y eso importa, porque este portafolio no es solo para la clase sino es algo que puedes seguir usando después.

---

Esta plantilla es solo el comienzo. Cuando termines de personalizarla para el curso, no la tires. Guárdala, sigue mejorándola, agrega nuevos proyectos cuando hagas más dashboards, actualiza tus habilidades y tu foto si hace falta.

El objetivo es que, el día que necesites mostrarle a alguien lo que sabes hacer con datos, tengas **una página limpia, clara y tuya** lista para compartir. Si algo no te queda claro (por ejemplo “no sé dónde está el botón de Publish to Web” o “no me aparece la foto”), pregúntanos. Sino también se lo puedes preguntar a tu IA de confianza que te ha de poder guiar. Es normal tener preguntas la primera vez. 

Keep it up!
