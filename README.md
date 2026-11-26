# Portafolio · Marcela Zúñiga

Portafolio de diseño industrial, UX/UI e interacción, publicado en GitHub Pages.

**Portafolio publicado:** [PEGA AQUÍ el link, por ejemplo https://marcezm.github.io/NOMBRE-DEL-REPO/]

![Captura de la landing](assets/img/captura-landing.png)

## Cómo está armado

```
index.html          landing
sobre-mi.html       página About me
proyectos/          una subpágina por proyecto (7)
css/style.css       sistema gráfico: paleta, tipografías, grilla, movimiento
js/script.js        scroll de la landing, menú, indicador de sección
js/cursor.js        rastro de color del cursor (componente adaptado)
js/sub.js           carga de imágenes en las subpáginas
assets/img/         imágenes y GIFs de los proyectos
README.md
```

Cómo se convierte en una web publicada: el repositorio tiene el `index.html` en la raíz, y GitHub Pages lo publica como sitio estático en una dirección pública. La landing enlaza con rutas relativas a `sobre-mi.html` y a cada archivo de `proyectos/`. Cada subpágina enlaza al repositorio del proyecto en GitHub y a su demo, que está publicada con Pages desde su propio repositorio.

## Proyectos

| # | Proyecto | Tipo | Repositorio | Experiencia |
|---|---|---|---|---|
| 01 | Dos realidades (T03 mediaPipe y OpenCV) | Curso | https://github.com/marcezm/dos-realidades | https://marcezm.github.io/dos-realidades/ |
| 02 | BIO//GLITCH (T06 Sonidos) | Curso | https://github.com/marcezm/BIO-GLITCH | https://marcezm.github.io/BIO-GLITCH/ |
| 03 | Vaho (T07 Tacto) | Curso | https://github.com/marcezm/vaho | https://marcezm.github.io/vaho/public/ |
| 04 | Nanai | Fuera del curso | https://github.com/marcezm/dis8645-2026-2-procesos-2/tree/main/00-proyecto-2/grupo-03 | No digital en Pages: imágenes y GIFs |
| 05 | Sin Vergüenza | Fuera del curso | https://github.com/marcezm/sin-verguenza | https://marcezm.github.io/sin-verguenza/ |
| 06 | Igneo | Fuera del curso | No aplica | Objeto físico: imágenes |
| 07 | Tool 360 | Fuera del curso | No aplica | Objeto físico: imágenes |

## Tecnologías

HTML, CSS, JavaScript, Canvas, GitHub Pages. Tipografías: Archivo Black y DM Sans.

---

## Conceptos

> Para cada concepto escribe tú: qué es, para qué lo usaste. Los fragmentos de código de HTML, CSS y JavaScript son de este portafolio; los de MQTT y otros, pégalos desde tus repos.

### HTML
**Qué es:** [ESCRIBE AQUÍ con tus palabras]
**Para qué lo usé:** [ESCRIBE AQUÍ]

```html
<h1 class="nombre">
  <span class="l1">Soy</span>
  <span class="l2">Marcela</span>
  <span class="l3">Zúñiga</span>
</h1>
```

### CSS
**Qué es:** [ESCRIBE AQUÍ con tus palabras]
**Para qué lo usé:** [ESCRIBE AQUÍ]

```css
:root{
  --marfil:#F5F0E8; --carbon:#29272B; --vino:#722B45;
  --pistacho:#B8D58A; --celeste:#8EC9DC; --rosa:#E7A6B5;
}
.nombre .l1{transform:translateX(calc(var(--p,0) * -14vw))}
```

### JavaScript
**Qué es:** [ESCRIBE AQUÍ con tus palabras]
**Para qué lo usé:** [ESCRIBE AQUÍ]

```js
function progreso(sec){
  var r = sec.getBoundingClientRect();
  var total = r.height - window.innerHeight;
  return Math.min(1, Math.max(0, -r.top / total));
}
```

### MQTT
**Qué es:** [ESCRIBE AQUÍ con tus palabras]
**Para qué lo usé (Vaho):** [ESCRIBE AQUÍ]

```js
[PEGA AQUÍ un fragmento de tu código MQTT del repo vaho: conexión, suscripción o publicación]
```

### GitHub Pages
**Qué es:** [ESCRIBE AQUÍ con tus palabras]
**Para qué lo usé:** [ESCRIBE AQUÍ]

### Otros (opcional)
[MediaPipe, Web Audio, Canvas u otro: qué es, para qué lo usaste y un fragmento de tu código]

---

## Reflexión del semestre

> Esta parte la escribes tú, con tus palabras y sin usar IA.

### Principales aprendizajes
[ESCRIBE AQUÍ]

### Desafíos y cómo los resolví
[ESCRIBE AQUÍ]

### Uso de IA durante el semestre
[ESCRIBE AQUÍ: en qué la usaste, para qué y qué decidiste tú]

---

## Créditos

| Qué | Autor | Fuente | Licencia |
|---|---|---|---|
| Archivo Black (tipografía) | Omnibus-Type | Google Fonts | SIL OFL 1.1 |
| DM Sans (tipografía) | Colophon Foundry | Google Fonts | SIL OFL 1.1 |
| Wind Stream Cursor (rastro del cursor en la landing), reescrito en JavaScript sin framework y con mi paleta | felix-au | https://21st.dev/@felix-au/components/wind-stream-cursor | MIT |
| Sin Vergüenza (proyecto de título al que programé la página) | Camil Gonzales | https://marcezm.github.io/sin-verguenza/ | [Confirmar con Camil] |
| Nanai (trabajo en equipo, 4 integrantes) | [Nombres del equipo] | Repositorio de Nanai | - |
| Tool 360 (trabajo en dupla) | Alen Barrientos y Marcela Zúñiga | Taller Industrial III | -|
| Imágenes, GIFs y fotos de los proyectos | Marcela Zúñiga | Archivo propio | - |
