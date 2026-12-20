# Molde

Editor de tipografías modulares en el navegador. Cada letra se arma sobre una grilla de 3 × 5 que comparte todo el abecedario: si movés la grilla, cambian todas las letras a la vez.

Es un solo archivo, `index.html`, sin instalación ni servidor: se abre con doble clic o desde GitHub Pages.

## Qué hace

- **Dibujar**: cada celda se divide en 4 triángulos, así hay diagonales y medias celdas. Con "Contagiar" prendido (arranca apagado), un cambio en una letra se vuelve regla para todas las letras donde se da la misma situación.
- **Esquinas**: arrastrás las esquinas del contorno de una letra para retocarla a mano, sin tocar las demás.
- **Mayúsculas y minúsculas**: el botón Mayúsculas/Minúsculas cambia de lado el abecedario. Las minúsculas tienen sus propias líneas horizontales y lugar para los descendentes; las dos cajas se guardan juntas y salen juntas en la fuente.
- **Varias letras a la vez**: Ctrl o Shift + clic, o el botón "Varias".
- **Mis tipografías**: galería de proyectos guardados, 9 modelos para empezar (entre ellos Rótulo, dibujada a mano con estas mismas herramientas) y copia de respaldo en `.json`. Los proyectos abiertos son pestañas; doble clic en una para cambiarle el nombre.
- **Tutorial**: 7 pasos la primera vez que se abre. Se repite desde Archivo → Repetir tutorial.
- **Desde foto**: subís la foto de una letra o de una palabra (dibujada, impresa, bordada) y Molde busca la grilla, el ancho y el redondeo que mejor la copian. Para una palabra, escribís qué dice y arrastrás sobre la foto para marcarla.
- **Importar tipografía** (.ttf, .otf, .woff): la reinterpreta en la grilla 3 × 5 para editarla.
- **Exportar**: PNG, SVG, OTF (la fuente instalable, con mayúsculas y minúsculas) y JSON. El OTF lleva el espaciado general, no el kerning por par.

## Dónde se guarda

Fuera de claude.ai, todo queda **solo en el navegador** de quien lo usa (localStorage). Si se borran los datos del navegador, se pierde: conviene bajar una copia desde "Mis tipografías". No hay cuentas ni servidor. Si Molde está abierto en dos pestañas, los proyectos de una no pisan los de la otra.

## Créditos

- Idea de grilla modular inspirada en LayByTheLake.
- Exportación e importación de fuentes con [opentype.js](https://opentype.js.org/) (MIT), que se carga desde cdnjs y se verifica con un hash (SRI) antes de ejecutarlo.

Licencia MIT, ver `LICENSE`.
