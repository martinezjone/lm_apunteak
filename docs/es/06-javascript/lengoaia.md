# El lenguaje

En la primera parte de la misión preparas los datos de la nave: nombre, combustible, tripulación y cálculos. Todo se ve en la **consola** y en el **ordenador de a bordo**; la página todavía no cambia.

Los ejemplos de estos apuntes usan otro caso (una excursión en autobús) para que tengas que adaptar el código a la misión, no copiarlo.

## JavaScript en una página

El código JavaScript va en un fichero aparte, que se enlaza desde el `<head>` con `defer`:

```html
<head>
  <meta charset="UTF-8">
  <title>Mi página</title>
  <script src="script.js" defer></script>
</head>
```

`defer` hace que el script se ejecute **cuando el navegador ya ha leído todo el HTML**. Así, cuando el código busque un elemento de la página, ese elemento ya existe. Si hay varios scripts con `defer`, se ejecutan en el orden en que aparecen.

!!! warning "Sin `defer`, el script del `<head>` falla"
    Sin `defer`, el script se ejecuta antes de que exista el `<body>`: si intenta seleccionar un elemento obtiene `null` y en la consola sale `Cannot read properties of null`.

No hay `main` ni compilación: el navegador lee el fichero de arriba abajo y ejecuta cada línea.

### La consola

Se abre con **F12** (pestaña *Consola*) y es tu herramienta principal:

- `console.log(x)` escribe en ella, como `System.out.println` en Java. No escribe en la página.
- Los errores salen en rojo, con el fichero y la línea.
- Puedes escribir JavaScript directamente y ver el resultado al momento.

El `;` final es opcional, pero lo ponemos siempre. Se distingue entre mayúsculas y minúsculas, y los comentarios son como en Java: `//` y `/* */`.

!!! example "Pruébalo en la consola"
    1. `console.log("hola")`
    2. `2 + 3`
    3. `console.log(hola)` (sin comillas). Lee el error.

!!! abstract "En la misión: arrancar"
    Abre `index.html` y `script.js`. Debajo del comentario de la sesión 1, escribe un `console.log` con un mensaje. Guarda, recarga y comprueba que sale en la consola. No da puntos, pero confirma que el ciclo guardar → recargar → consola funciona.

## Variables y tipos

En JavaScript no se escribe el tipo: no hay `int` ni `String`. El tipo lo tiene el **valor**, no la variable.

```js
const destino = "Donostia";
let plazas = 55;
```

- **`const`**: no se puede reasignar (como `final` en Java).
- **`let`**: se puede reasignar.
- **`var`**: la forma antigua. No la usamos.

Regla: **empieza con `const`; si necesitas cambiar el valor, `let`.**

| Tipo | Ejemplo | Detalle |
|---|---|---|
| `string` | `"Donostia"`, `'Donostia'` | Comillas simples o dobles, da igual |
| `number` | `55`, `3.5` | Un único tipo para enteros y decimales |
| `boolean` | `true`, `false` | |
| `undefined` | | Valor de una variable que no tiene valor |
| `null` | | Ausencia de valor a propósito |

`typeof` dice de qué tipo es un valor:

```js
console.log(typeof "55");   // "string"
console.log(typeof 55);     // "number"
```

Una variable `let` puede cambiar de tipo (`let x = 5; x = "hola";`) y no hay compilador que te avise: tienes que vigilar el tipo tú.

!!! example "Pruébalo en la consola"
    1. `let x = 10; typeof x` y después `x = "diez"; typeof x`
    2. `const y = 5; y = 6;` Lee el error.
    3. `"5" + 3` y `5 + 3`

!!! abstract "En la misión: retos 1 y 2"
    Declara `nombreNave` (texto) y muéstrala con `console.log`. Declara `combustible` con un número de litros. En el ordenador de a bordo, `combustible` tiene que salir como `number`, no como `string`.

## Arrays

```js
const alumnado = ["Ane", "Iker", "Nora"];
console.log(alumnado[0]);        // "Ane"
console.log(alumnado.length);    // 3  (propiedad: SIN paréntesis)
```

Diferencias con Java:

- No se declara ni el tamaño ni el tipo, y crecen solos.
- Fuera de rango no hay excepción: `alumnado[10]` devuelve `undefined`.
- `const` no congela el contenido: se puede añadir elementos a un array `const`, lo que no se puede es asignarle otro array.

Para añadir y quitar elementos:

| Método | Qué hace | Devuelve |
|---|---|---|
| `push(x)` | Añade `x` al final | La nueva longitud |
| `pop()` | Quita el último | El elemento quitado |

```js
alumnado.push("Jon");            // ["Ane", "Iker", "Nora", "Jon"]
const ultimo = alumnado.pop();   // quita "Jon" y lo devuelve
```

### Al principio o en medio

Para trabajar por el **principio** hay dos métodos equivalentes a `push` y `pop`:

| Método | Qué hace | Devuelve |
|---|---|---|
| `unshift(x)` | Añade `x` al principio | La nueva longitud |
| `shift()` | Quita el primero | El elemento quitado |

```js
const alumnado = ["Ane", "Iker", "Nora"];
alumnado.unshift("Jon");             // ["Jon", "Ane", "Iker", "Nora"]
const primero = alumnado.shift();    // quita "Jon" y lo devuelve
```

Para una **posición cualquiera** se usa `splice(posicion, cuantosQuitar, ...nuevos)`:

```js
const alumnado = ["Ane", "Iker", "Nora"];

// Insertar: en la posición 1, quita 0 y mete "Jon"
alumnado.splice(1, 0, "Jon");    // ["Ane", "Jon", "Iker", "Nora"]

// Quitar: en la posición 2 (ahora es "Iker"), quita 1
alumnado.splice(2, 1);           // ["Ane", "Jon", "Nora"]

// Reemplazar: en la posición 0 ("Ane"), quita 1 y mete "Maite"
alumnado.splice(0, 1, "Maite");  // ["Maite", "Jon", "Nora"]
```

Recuerda que las posiciones empiezan en 0 y que cada `splice` trabaja sobre el array tal como lo ha dejado el anterior.

`splice` devuelve un **array** con los elementos que ha quitado (`["Iker"]` en el ejemplo), no el elemento suelto.

Si sabes el valor pero no la posición, `indexOf` te la da (o `-1` si no está):

```js
const pos = alumnado.indexOf("Jon");   // 1
alumnado.splice(pos, 1);               // quita "Jon"
```

!!! note "En la misión solo necesitas `push`"
    El resto es para que sepas que existe y lo reconozcas cuando lo veas en ejemplos de internet.

!!! example "Pruébalo en la consola"
    1. `const lista = ["a", "b", "c"]; lista[10]`
    2. `lista.push("d")`: mira qué devuelve y cómo queda `lista`.
    3. `lista = []` (error) frente a `lista.push("e")` (válido).

!!! abstract "En la misión: reto 3"
    Declara `tripulacion`, un array con al menos 3 nombres. Pon los nombres que quieras: luego aparecerán en la página.

## Pedir datos al usuario

`prompt("pregunta")` abre una ventana para pedir datos al usuario.

!!! note "Qué devuelve `prompt()`"
    - Si pulsas **Aceptar**, devuelve un `string`. Si escribes `20`, devuelve `"20"`. Si aceptas con el campo vacío, devuelve `""`.
    - Si pulsas **Cancelar**, devuelve `null`.

Y aquí está la trampa más importante de JavaScript: **`+` con un texto concatena**.

```js
console.log(30 + 20);        // 50
console.log("30" + "20");    // "3020"
console.log("5" + 3);        // "53"
console.log("5" * 3);        // 15   (*, - y / sí convierten a número)
```

Para pasar un texto a número se usa `Number()`. Si no puede convertirlo, devuelve `NaN` (*Not a Number*, que curiosamente es de tipo `number`):

```js
const extra = prompt("¿Cuántas personas más vienen?");   // se escribe 5
const total = plazas + Number(extra);                     // 60
Number("hola");                                           // NaN
```

!!! note "Comprueba la entrada antes de convertirla a número"
    `Number(null)` y `Number("")` devuelven `0`. Para saber si se canceló la entrada o si el campo quedó vacío, comprueba `extra === null` o `extra === ""` antes de usar `Number()`.

!!! example "Pruébalo en la consola"
    Antes de pulsar Intro, **piensa qué va a salir**:

    1. `"400" + "100"` y `400 + 100`
    2. `"10" - 2` y `"10" + 2`
    3. `Number("25")`, `Number("hola")` y `typeof NaN`

!!! abstract "En la misión: retos 4 y 5"
    Pide con `prompt` el nombre del comandante (`comandante`). Pide también los litros extra (`extra`) y calcula `combustibleTotal` sumando `combustible` y `extra`. En el ordenador de a bordo, `extra` saldrá como `string` y `combustibleTotal` tiene que salir como `number`. Si ves algo como `"400100"`, te falta `Number()`.

!!! tip "Los `prompt` salen en cada recarga"
    Cuando te canses de contestarlos (en la segunda parte), coméntalos y pon un valor fijo. Los puntos ya ganados no se pierden:
    ```js
    // const comandante = prompt("...");
    const comandante = "Maialen";
    ```

## Funciones

En JavaScript las funciones son **valores**: se pueden guardar en una variable. En el curso las escribimos así:

```js
const calcularPrecio = function (km, precioKm) {
  return km * precioKm;
};

console.log(calcularPrecio(100, 1.5));   // 150
```

- Los parámetros no llevan tipo, y el resultado tampoco.
- Sin `return`, la función devuelve `undefined`.
- **Con paréntesis se ejecuta; sin paréntesis es la función en sí.** `calcularPrecio` y `calcularPrecio(100, 1.5)` son cosas distintas.
- Como está guardada en una `const`, solo existe **a partir de su línea**: si la llamas antes, da error.
- Las variables declaradas dentro de la función son locales.

!!! example "Pruébalo en la consola"
    1. `const saludar = function (nombre) { return "Hola, " + nombre; };` y después `saludar("Ane")`
    2. Escribe `saludar` sin paréntesis.

!!! abstract "En la misión: reto 6"
    Crea la función `calcularCombustible(distancia, consumo)`, que devuelva la distancia multiplicada por el consumo. Para probarla, muestra `calcularCombustible(225, 2)` con `console.log`: tiene que dar `450`.

## Condiciones y comparaciones

`if`/`else` es igual que en Java. Lo que cambia es la comparación de igualdad:

```js
console.log(5 == "5");     // true   (== convierte los tipos antes de comparar)
console.log(5 === "5");    // false  (=== compara valor Y tipo)
console.log(0 == "");      // true   (sorpresa)
```

Regla: **usa siempre `===` y `!==`**.

En una condición, `0`, `""`, `NaN`, `null`, `undefined` y `false` cuentan como falsos.

```js
let hayPlazas;
if (total <= plazas) {
  hayPlazas = true;
} else {
  hayPlazas = false;
}
```

!!! example "Pruébalo en la consola"
    `5 === "5"`, `5 == "5"`, `0 == ""`, `null == undefined`

!!! abstract "En la misión: reto 7"
    Crea `puedeDespegar` con un `if`: tiene que valer `true` si `combustibleTotal` es mayor o igual que el combustible necesario para llegar a Marte. Ese necesario lo calculas con tu función y los datos que ya vienen al principio de `script.js`: `distanciaMarte` y `consumoPorMillon`. No los vuelvas a declarar.

## El bucle `for` con arrays

El `for` clásico es **igual que en Java**. Para recorrer un array se usa `length`:

```js
for (let i = 0; i < alumnado.length; i++) {
  console.log("Alumno " + (i + 1) + ": " + alumnado[i]);
}
```

Fíjate en el paréntesis de `(i + 1)`: sin él, `"Alumno " + i + 1` concatena y escribe `Alumno 01`.

!!! example "Pruébalo en la consola"
    1. Un `for` que muestre del 1 al 10.
    2. Cambia `<` por `<=` al recorrer un array y mira el `undefined` del final.

!!! abstract "En la misión: reto 8"
    Crea la función `mostrarTripulacion()`, que muestre en la consola cada nombre de `tripulacion` con un `for`. Después, **llámala** para ver el resultado. Con este reto terminas la primera parte.

## Comprueba que lo has entendido

1. ¿Qué tipo tiene `"400"`? ¿Y `400`?
2. ¿Por qué se puede hacer `push` en un array declarado con `const`?
3. ¿Qué dan `"3" + 4` y `"3" * 4`?
4. ¿Qué diferencia hay entre `f` y `f()`?
5. ¿Qué escribe `"Alumno " + 0 + 1`?

??? note "Respuestas"
    1. `string` y `number`.
    2. Porque `const` solo impide reasignar la variable, no cambiar su contenido.
    3. `"34"` y `12`.
    4. `f` es la función; `f()` la ejecuta.
    5. `"Alumno 01"`: como hay un texto, `+` concatena.
