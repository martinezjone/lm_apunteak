# El DOM

En la segunda parte de la misión enciendes el panel: el nombre de la nave aparece en la página, el planeta cambia, el cohete se pinta y la tripulación sube a bordo. Para eso, JavaScript tiene que modificar la página.

## Qué es el DOM

Cuando el navegador lee el HTML, construye un **árbol de objetos**: un objeto por cada etiqueta, colgado de su etiqueta padre. Es el mismo árbol que ya conoces de HTML y XML. Ese árbol es el **DOM** (*Document Object Model*), y su raíz es el objeto `document`.

JavaScript puede leer y cambiar ese árbol mientras la página se muestra, y el navegador actualiza la pantalla al momento.

Casi todo lo que vas a hacer sigue el mismo patrón:

1. **Seleccionar** el elemento.
2. **Cambiarlo** (texto, atributo, clase, estilo).
3. Si el elemento es nuevo, **colgarlo** en la página.

## Seleccionar un elemento y cambiar su texto

Para seleccionar por `id` se usa `getElementById`:

```html
<h2 id="destino">Sin destino</h2>
```

```js
const titulo = document.getElementById("destino");
titulo.textContent = "Donostia";
```

- Devuelve el elemento, o **`null`** si no existe.
- El `id` va **sin `#`**. Cuando un enunciado dice `#nombre-nave` (notación CSS), en `getElementById` se escribe `"nombre-nave"`.
- `textContent` es el texto del elemento: se lee y se asigna como una variable.

!!! example "Pruébalo en la consola de la misión"
    Abre `index.html` y escribe en la consola:

    1. `document.getElementById("nombre-nave")`
    2. `document.getElementById("nombre-nave").textContent = "Prueba"`: la página cambia al instante.
    3. `document.getElementById("no-existe")`: devuelve `null`.

    Recarga la página para deshacer los cambios.

!!! abstract "En la misión: retos 1 y 2"
    Escribe el valor de `nombreNave` en `#nombre-nave` y el de `comandante` en `#nombre-comandante`. Usa las variables de la primera parte, no escribas los nombres a mano.

!!! warning "`Cannot read properties of null`"
    Es el error más frecuente de esta parte: `getElementById` no ha encontrado el elemento. Revisa el `id`: mayúsculas, guiones o una `#` que sobra.

## Atributos, clases y estilos

### Atributos

Los atributos HTML se manejan como propiedades del elemento:

```js
const foto = document.getElementById("foto");
foto.src = "img/playa.jpg";
foto.alt = "Playa de la Concha";
```

También existe la forma general `setAttribute("src", "...")` y `getAttribute("src")`.

### Clases

Es la forma recomendada de cambiar el aspecto: las reglas ya están escritas en el CSS, y JavaScript solo pone o quita la clase. Así el aspecto queda en el CSS y el comportamiento en JavaScript.

```js
const tarjeta = document.getElementById("tarjeta");
tarjeta.classList.add("destacada");       // añade la clase
tarjeta.classList.remove("destacada");    // la quita
tarjeta.classList.toggle("destacada");    // si está la quita; si no, la pone
```

### Estilos

Para un cambio puntual, se puede cambiar una propiedad CSS directamente con `style`:

```js
titulo.style.color = "tomato";
titulo.style.backgroundColor = "black";
```

Las propiedades CSS con guion se escriben en *camelCase* (`background-color` → `backgroundColor`), y el valor va siempre entre comillas.

!!! example "Pruébalo en la consola de la misión"
    1. `document.getElementById("cohete").classList.add("cohete-azul")`
    2. `document.getElementById("panel").classList.toggle("luces-on")` varias veces.
    3. `document.getElementById("titulo-mision").style.color = "tomato"`

!!! abstract "En la misión: retos 3, 4, 5 y 6"
    - Reto 3: cambia el `src` y el `alt` de la imagen `#planeta`. La imagen nueva es `img/marte.svg`.
    - Reto 4: pinta el cohete añadiendo a `#cohete` una de estas clases: `cohete-rojo`, `cohete-azul`, `cohete-verde` o `cohete-dorado`.
    - Reto 5: enciende las luces añadiendo la clase `luces-on` a `#panel`.
    - Reto 6: cambia el color del título `#titulo-mision` con `style`.

## Crear elementos

Un elemento creado con JavaScript **no aparece en la página hasta que lo cuelgas** de otro que ya esté en ella. Son cuatro pasos:

```js
const lista = document.getElementById("lista-alumnado");

const tarjeta = document.createElement("article");   // 1. crear
tarjeta.textContent = "Ane";                          // 2. rellenar
tarjeta.classList.add("alumno");                      // 3. dar la clase (para el diseño)
lista.appendChild(tarjeta);                           // 4. colgar
```

Para meter un elemento dentro de otro, se cuelga del primero con `appendChild`:

```js
const nombre = document.createElement("h3");
nombre.textContent = "Ane";
tarjeta.appendChild(nombre);    // el h3 dentro del article
```

Si tienes que crear varias tarjetas iguales, mete los pasos en una **función** y llámala dentro de un `for`:

```js
const crearTarjeta = function (texto) {
  const tarjeta = document.createElement("article");
  tarjeta.textContent = texto;
  tarjeta.classList.add("alumno");
  lista.appendChild(tarjeta);
};

for (let i = 0; i < alumnado.length; i++) {
  crearTarjeta(alumnado[i]);
}
```

!!! note "¿Y `innerHTML`?"
    Verás en internet que también se puede escribir HTML como texto con `innerHTML`. No lo usamos: es inseguro si el texto lo escribe el usuario, y no te enseña cómo se construye el DOM.

!!! example "Pruébalo en la consola de la misión"
    1. Crea un `article` con un nombre, dale la clase `astronauta` y cuélgalo de `document.getElementById("tripulacion")`.
    2. Repite sin la última línea (`appendChild`): no se ve nada.

!!! abstract "En la misión: retos 7 y 8"
    - Reto 7: crea **una** tarjeta de astronauta (clase `astronauta`) y añádela a `#tripulacion`.
    - Reto 8: con un `for`, crea una tarjeta por cada nombre de `tripulacion`. Si dejaste la del reto 7, bórrala para que no salga repetida.

## Seleccionar varios elementos y borrarlos

`querySelector` y `querySelectorAll` seleccionan con **selectores CSS**, los mismos que usas en tus hojas de estilo:

```js
document.querySelector("#menu");          // el primero que coincida (o null)
document.querySelectorAll(".aviso");      // TODOS los que coincidan
```

`querySelectorAll` devuelve una **lista** que se recorre con `for`, `[i]` y `length`, igual que un array.

Para borrar un elemento de la página se usa `elemento.remove()`. Para borrar varios, se recorre la lista:

```js
const avisos = document.querySelectorAll(".aviso");
for (let i = 0; i < avisos.length; i++) {
  avisos[i].remove();
}
```

!!! warning "Se borra cada elemento, no la lista"
    `avisos.remove()` da el error `avisos.remove is not a function`: la lista no tiene `remove`, cada elemento sí.

!!! abstract "En la misión: reto 9"
    Elimina las alertas del panel (clase `alerta`). Con este reto llegas a 100 puntos: pulsa **¡DESPEGUE!**

## Comprueba que lo has entendido

1. ¿Qué devuelve `getElementById` si el `id` no existe?
2. ¿Qué diferencia hay entre `classList.add` y `classList.toggle`?
3. ¿Cómo se escribe en JavaScript la propiedad CSS `font-size`?
4. ¿Aparece en la página un elemento recién creado con `createElement`?
5. ¿Qué diferencia hay entre `querySelector` y `querySelectorAll`?

??? note "Respuestas"
    1. `null`.
    2. `add` siempre pone la clase; `toggle` la pone si no está y la quita si está.
    3. `fontSize`.
    4. No, hasta que se cuelga de la página con `appendChild`.
    5. `querySelector` devuelve el primer elemento que coincide; `querySelectorAll`, una lista con todos.
