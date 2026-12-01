# Errores y chuleta

## Leer los errores de la consola

Si algo no funciona, abre la consola (F12). El mensaje rojo dice qué ha fallado y en qué línea.

| Mensaje | Qué significa | Qué hacer |
|---|---|---|
| `X is not defined` | Usas una variable que no existe: está mal escrita o todavía no se ha creado | Revisa mayúsculas y que esté declarada **antes** de usarla |
| `Cannot read properties of null` | `getElementById` no ha encontrado el elemento | Compara el `id` con el de `index.html` (sin `#`) |
| `Assignment to constant variable` | Intentas cambiar una `const` | Usa `let` |
| `Identifier 'X' has already been declared` | Has declarado dos veces la misma variable | Quita una. `distanciaMarte` y `consumoPorMillon` ya vienen declaradas |
| `X is not a function` | Llamas como función a algo que no lo es | Revisa el nombre, o si falta `[i]` |
| `Unexpected token` / `missing )` | Error de sintaxis: falta un paréntesis, una llave o una comilla | Revisa la línea que indica la consola |

- Un **error de sintaxis** hace que no se ejecute **nada** del fichero: la nave se queda apagada.
- Un **error al ejecutar** para el script **en esa línea**: lo anterior sí se ha ejecutado, lo siguiente no.

## Fallos que no dan error

- No has guardado el fichero, o no has recargado la página.
- Miras la página en vez de la consola: `console.log` no escribe en la página.
- Comillas tipográficas (“ ”) copiadas de un documento en vez de rectas (`"`).
- Un nombre de clase mal escrito (`cohete_rojo`): no da error, pero no cambia nada.
- Has creado un elemento pero no lo has colgado con `appendChild`.

## Chuleta

| Quiero… | Escribo… |
|---|---|
| Ver algo en la consola | `console.log(x);` |
| Guardar un dato | `const x = 5;` / `let x = 5;` |
| Saber el tipo | `typeof x` |
| Pedir un dato (¡llega como texto!) | `prompt("...")` |
| Convertir a número | `Number(texto)` |
| Una lista | `const l = ["a", "b"]; l[0]; l.length; l.push("c");` |
| Una función | `const f = function (a, b) { return a * b; };` |
| Comparar | `===`, `!==`, `>=`, `<=` |
| Recorrer un array | `for (let i = 0; i < l.length; i++) { ... l[i] ... }` |
| Seleccionar un elemento | `document.getElementById("id")` / `document.querySelector("#id")` |
| Seleccionar varios | `document.querySelectorAll(".clase")` |
| Cambiar el texto | `elemento.textContent = "..."` |
| Cambiar un atributo | `elemento.src = "..."` / `elemento.setAttribute("src", "...")` |
| Poner o quitar una clase | `elemento.classList.add("c")` / `.remove("c")` / `.toggle("c")` |
| Cambiar un estilo | `elemento.style.color = "gold"` |
| Crear y colgar un elemento | `const e = document.createElement("article"); padre.appendChild(e);` |
| Borrar un elemento | `elemento.remove()` |
