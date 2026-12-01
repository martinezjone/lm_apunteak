# JavaScript: Misión Txurdi-1

Hasta ahora las páginas que has hecho son estáticas: el HTML define el contenido y el CSS, el aspecto. Con **JavaScript** la página puede cambiar mientras se muestra: escribir textos, cambiar imágenes, poner o quitar clases CSS o crear elementos nuevos.

Vas a aprenderlo con un reto: la **Misión Txurdi-1**. Tienes una página de lanzamiento a Marte que está apagada, y tu trabajo es encenderla escribiendo JavaScript.

[Descargar la Misión Txurdi-1](../../descargas/mision-txurdi-1-es.zip){ .md-button .md-button--primary }

## Qué hay en la carpeta

| Fichero | Para qué |
|---|---|
| `index.html` | La página de la misión. Ábrela con el navegador (doble clic); no hace falta servidor. |
| `script.js` | **Tu fichero.** Los retos están escritos como comentarios: escribe tu código debajo de cada uno. |
| `estilos.css`, `textos.js`, `comprobador.js`, `img/` | La página y el marcador. **No los toques.** |

## Cómo se trabaja

Repite este ciclo cada vez que escribas algo:

> Escribo en `script.js` → **guardo** → **recargo** la página → miro la **consola** (F12) → pulso **Comprobar misión**.

- Cada reto superado suma puntos. Son 17 retos y 100 puntos; con 100 se desbloquea el **despegue** del cohete.
- Los retos que no superas muestran una **pista** en el marcador.
- El **ordenador de a bordo** (en el marcador) enseña el valor y el tipo de cada variable que creas. Te sirve para comprobar que has guardado lo que creías.
- Los puntos se guardan en el navegador: puedes recargar y cerrar la página sin perderlos.

!!! warning "Escribe los nombres tal cual"
    El marcador busca tus variables y los elementos de la página por su nombre: `nombreNave`, `combustibleTotal`, `#planeta`… Si escribes `nombrenave`, para el marcador no existe.

## Las dos partes de la misión

| Parte | Qué aprendes | Retos | Apuntes |
|---|---|---|---|
| **1. Preparar la misión** | El lenguaje: variables, tipos, arrays, `prompt`, funciones, `if` y `for` | 8 retos | [El lenguaje](lengoaia.md) |
| **2. Encender el panel** | El DOM: cambiar la página desde JavaScript | 9 retos | [El DOM](dom.md) |

Los apuntes están ordenados igual que los retos: cada apartado termina con el reto que puedes hacer con lo que acabas de ver. Si te atascas, mira [Errores y chuleta](txuleta.md).

!!! note "Si vienes de Java"
    Casi toda la sintaxis te va a sonar: `if`, `for`, operadores, llaves y `;`. En los apuntes nos centramos en lo que **cambia** respecto a Java, que es donde están las trampas.
