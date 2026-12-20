# Molde

Editor de tipografías modulares en el navegador. Cada letra se arma sobre una grilla de 3 × 5 que comparte todo el abecedario: si movés la grilla, cambian todas las letras a la vez.

Es un solo archivo, `index.html`, sin instalación ni servidor: se abre con doble clic o desde GitHub Pages.

## Qué hace

- **Dibujar**: cada celda se divide en 4 triángulos, así hay diagonales y medias celdas. Con "Contagiar" (viene apagado), un cambio en una letra se vuelve regla para todas las letras donde se da la misma situación.
- **Esquinas**: arrastrás las esquinas del contorno de una letra para retocarla a mano, sin tocar las demás.
- **Mayúsculas y minúsculas**: dos cajas que se editan por separado y se exportan juntas.
- **Tutorial**: un recorrido de 7 pasos la primera vez; se repite desde Archivo.
- **Varias letras a la vez**: Ctrl o Shift + clic, o el botón "Varias".
- **Mis tipografías**: galería de proyectos guardados, distintos modelos para empezar y copia de respaldo en `.json`.
- **Desde foto**: subís la foto de una letra o de una palabra (dibujada, impresa, bordada) y Molde busca la grilla, el ancho y el redondeo que mejor la copian. Para una palabra, escribís qué dice y arrastrás sobre la foto para marcarla.
- **Importar tipografía** (.ttf, .otf, .woff): la reinterpreta en la grilla 3 × 5 para editarla.
- **Exportar**: PNG, SVG, OTF (la fuente instalable) y JSON.

## Dónde se guarda

Fuera de claude.ai, todo queda **solo en el navegador** de quien lo usa (localStorage). Si se borran los datos del navegador, se pierde: conviene bajar una copia desde "Mis tipografías". No hay cuentas ni servidor.

## Créditos

- Idea de grilla modular inspirada en LayByTheLake.
- Exportación e importación de fuentes con [opentype.js](https://opentype.js.org/) (MIT), que se carga desde cdnjs.

Licencia MIT, ver `LICENSE`.
