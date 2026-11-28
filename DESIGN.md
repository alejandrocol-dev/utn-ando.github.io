---
name: UTN Ando
description: El apunte de la cátedra que todos fotocopian, con cada guía marcada con fibrón.
colors:
  toner-ink: "#161616"
  photocopy-paper: "#f6f6f2"
  desk-grey: "#cfcfca"
  field-white: "#ffffff"
  muted-ink: "#4a4a48"
  negative-paper: "#171715"
  negative-desk: "#070707"
  negative-ink: "#ecece6"
  negative-muted: "#b9b9b2"
  marker-yellow: "#ffe600"
  marker-pink: "#ff4fa3"
  marker-mint: "#35e0b2"
  marker-orange: "#ffb347"
  marker-cyan: "#55d6ff"
  marker-lime: "#c6f135"
  marker-lilac: "#c9a4ff"
  marker-coral: "#ff7a6b"
  margin-note-pink: "#c0185f"
typography:
  display:
    fontFamily: "Big Shoulders Display, Arial Narrow, Impact, sans-serif"
    fontSize: "clamp(3.1rem, 10vw, 5.6rem)"
    fontWeight: 900
    lineHeight: 0.88
    letterSpacing: "-0.005em"
  headline:
    fontFamily: "Big Shoulders Display, Arial Narrow, Impact, sans-serif"
    fontSize: "2.2rem"
    fontWeight: 900
    lineHeight: 1
  guide-name:
    fontFamily: "Big Shoulders Display, Arial Narrow, Impact, sans-serif"
    fontSize: "clamp(2.6rem, 10vw, 3.8rem)"
    fontWeight: 900
    lineHeight: 0.92
  body:
    fontFamily: "Courier Prime, Courier New, monospace"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.55
  label:
    fontFamily: "Courier Prime, Courier New, monospace"
    fontSize: "0.92rem"
    fontWeight: 700
  reading:
    fontFamily: "Lexend, system-ui, sans-serif"
    fontSize: "0.95rem"
    fontWeight: 400
    lineHeight: 1.6
  handwriting:
    fontFamily: "Caveat, Segoe Script, cursive"
    fontSize: "1.9rem"
    fontWeight: 700
rounded:
  none: "0px"
spacing:
  sm: "8px"
  md: "16px"
  lg: "28px"
  xl: "44px"
components:
  search-field:
    backgroundColor: "{colors.field-white}"
    textColor: "{colors.toner-ink}"
    rounded: "{rounded.none}"
    height: "52px"
    padding: "12px 14px"
  chip:
    backgroundColor: "{colors.photocopy-paper}"
    textColor: "{colors.toner-ink}"
    rounded: "{rounded.none}"
    height: "44px"
    padding: "0 12px"
  chip-selected:
    backgroundColor: "{colors.toner-ink}"
    textColor: "{colors.photocopy-paper}"
---

# Design System: UTN Ando

## Overview

**Creative North Star: "El apunte de la cátedra"**

La página es una hoja fotocopiada que todos los estudiantes conocen: tóner negro sobre papel de copiadora, una grapa torcida, bordes oscurecidos donde la hoja se despega del vidrio. Cada guía es una línea del apunte, y su nombre-gerundio está marcado con un resaltador fluorescente distinto. Suena a estudiantes, no a institución: directa, un poco desprolija a propósito, y siempre legible.

El sistema es plano y sin esquinas redondeadas. La jerarquía sale del tamaño y del peso de la tipografía condensada, y el color aparece solo como resaltador. No hay tarjetas, sombras de interfaz ni íconos decorativos. En modo oscuro la hoja pasa a ser un negativo de fotocopia (tinta clara sobre papel casi negro) y los resaltadores siguen igual de vivos.

**Key Characteristics:**
- Una sola hoja centrada sobre una mesa gris, con grapa y bordes de tóner.
- Gerundios gigantes en tipografía condensada, cada uno con su resaltador.
- Texto a máquina de escribir para todo lo que se lee.
- Una nota a mano en rosa como único gesto personal.
- Cero redondeos: bordes rectos, líneas gruesas de tinta.

## Colors

Tinta negra y papel casi blanco, más ocho colores de resaltador. El color nunca decora: marca.

### Primary
- **Tóner negro** (#161616): texto, líneas gruesas, bordes de campos y el texto sobre cualquier resaltador.

### Secondary
- **Amarillo fibrón** (#ffe600): resaltador de "Sistemas" y de la primera guía.
- **Rosa fibrón** (#ff4fa3): "gratis y abiertas" y una guía.
- **Menta, naranja, celeste, lima, lila y coral** (#35e0b2, #ffb347, #55d6ff, #c6f135, #c9a4ff, #ff7a6b): resaltadores de las demás guías, en ciclo de ocho.

### Neutral
- **Papel de fotocopia** (#f6f6f2): la hoja.
- **Mesa gris** (#cfcfca): el fondo detrás de la hoja.
- **Blanco de campo** (#ffffff): fondo del buscador.
- **Tinta tenue** (#4a4a48): autor, datos secundarios.
- **Negativo** (#171715 hoja, #070707 mesa, #ecece6 tinta, #b9b9b2 tenue): el modo oscuro.
- **Nota rosa** (#c0185f): la nota a mano.

### Named Rules
**The Marker-Only Rule.** El color existe solo como resaltador sobre texto. Ningún fondo, borde ni botón usa color de marca.

**The Black-On-Marker Rule.** El texto sobre un resaltador es siempre #161616, en claro y en oscuro. Nunca texto claro sobre una banda de color.

## Typography

**Display Font:** Big Shoulders Display (con Arial Narrow, Impact)
**Body Font:** Courier Prime (con Courier New)
**Reading Font:** Lexend (con la sans del sistema), para lo que describe a cada guía
**Handwriting:** Caveat, una sola vez

**Character:** Un condensado pesado de cartel contra una máquina de escribir tranquila. El contraste de escala es el diseño.

### Hierarchy
- **Display** (900, clamp(3.1rem, 10vw, 5.6rem), 0.88): el título de la página, en mayúsculas.
- **Headline** (900, 2.2rem, 1): los años y "El equipo original", con una línea gruesa debajo.
- **Guide name** (900, clamp(2.6rem, 10vw, 3.8rem), 0.92): el gerundio de cada guía, en mayúsculas y siempre resaltado.
- **Body** (400, 1rem, 1.55): la bajada y el resto del apunte, en Courier Prime.
- **Reading** (Lexend 400, 0.95rem, 1.6): la descripción de cada guía, con un máximo de 58 caracteres por línea; la materia va en Lexend 600 a 1.08rem y el autor en 0.85rem.
- **Label** (700, 0.92rem): etiquetas, chips, nombres de materia en negrita.

### Named Rules
**The Whole-Word Rule.** Un gerundio nunca se parte a mitad de palabra: el tamaño se ajusta para que entre entero en 375 px.

## Layout

Una columna de hoja de hasta 980 px, centrada, con 56 px de margen superior y padding lateral de 20 px a 80 px según el ancho. En pantallas de 640 px o menos la hoja ocupa todo el ancho, sin mesa. Cada guía es una fila: a partir de 820 px, el gerundio ocupa 5/11 y los datos 6/11; en celular se apilan. Ritmo vertical: 20 a 24 px dentro de una fila, 40 px entre años, 52 px antes del equipo, y más espacio arriba de un título que abajo.

## Elevation & Depth

Plano. La profundidad es de papel: la hoja flota sobre la mesa con una sombra larga y difusa (`0 24px 50px -24px`), y sus bordes laterales se oscurecen con un degradado de tóner. Ningún elemento de interfaz tiene sombra.

### Named Rules
**The Paper-Only Rule.** Solo la hoja tiene sombra. Botones, campos y filas son planos.

## Shapes

Rectos. Radio 0 en todos lados: campos, chips, retratos y la grapa (una barra de 64 × 5 px apenas rotada). Las líneas son gruesas (3 px) para estructura y finas (1 px) para separar filas.

## Components

### Search field
- **Shape:** recto, borde de 3 px de tinta, 52 px de alto.
- **Style:** fondo blanco (#ffffff), texto a máquina de 1.1rem, con etiqueta visible "Buscá tu materia:" encima.
- **Focus:** contorno de 3 px de tinta con 3 px de separación.

### Chips (filtro por año)
- **Style:** borde de 2 px de tinta, sin relleno, 44 px de alto.
- **State:** el seleccionado se invierte (fondo tinta, texto papel).

### Guide row
- **Shape:** fila separada por una línea de 1 px, sin caja.
- **Structure:** gerundio resaltado a la izquierda; materia en negrita, descripción y autor a la derecha.
- **Hover / Focus:** la banda del resaltador se engrosa hasta cubrir todo el alto y la materia se subraya. El foco usa contorno de tinta de 3 px.
- **Motion:** al aparecer, el resaltador barre de izquierda a derecha una vez (0.75 s, ease-out exponencial). Con movimiento reducido se ve completo desde el inicio.

### Highlighter mark
- **Style:** banda de color al 78 % del alto, desplazada hacia abajo como un trazo de fibrón, con texto negro.

### Theme toggle (modo claro u oscuro)
- **Style:** ícono de un círculo medio lleno, dibujado en SVG, 18 px, sin borde ni fondo, en tinta tenue; en hover pasa a tinta. Área táctil de 44 × 44 px.
- **Place:** al final de la cabecera, a la derecha de "Sumá tu guía".
- **Behavior:** cambia al modo opuesto del que se ve, lo recuerda en el navegador y, si nunca se tocó, sigue al dispositivo.

### Signature (retratos del equipo)
- Foto de GitHub en blanco y negro con contraste alto y una trama de puntos de semitono encima, borde de 2 px, 76 px. Si la imagen falla, quedan las iniciales.

## Do's and Don'ts

### Do:
- **Do** usar el resaltador como único color, con texto #161616.
- **Do** mantener cada gerundio entero y en mayúsculas en Big Shoulders Display 900.
- **Do** dejar que la jerarquía salga del tamaño y el peso, con líneas de 3 px de tinta.
- **Do** mantener los objetivos táctiles en 44 px o más.

### Don't:
- **Don't** usar tarjetas, íconos decorativos, sombras de interfaz ni esquinas redondeadas.
- **Don't** poner texto claro sobre un resaltador, ni en modo oscuro.
- **Don't** agregar una segunda nota a mano: la única es la marginal rosa.
- **Don't** usar color de resaltador en fondos, bordes o botones.
