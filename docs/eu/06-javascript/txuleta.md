# Erroreak eta txuleta

## Kontsolako erroreak irakurri

Zerbaitek funtzionatzen ez badu, ireki kontsola (F12). Mezu gorriak zerk huts egin duen eta zein lerrotan esaten du.

| Mezua | Zer esan nahi du | Zer egin |
|---|---|---|
| `X is not defined` | Existitzen ez den aldagai bat erabiltzen ari zara: gaizki idatzita dago edo oraindik ez da sortu | Berrikusi maiuskulak, eta erabili **aurretik** deklaratuta dagoela |
| `Cannot read properties of null` | `getElementById`-k ez du elementua aurkitu | Konparatu `id`-a `index.html`-koarekin (`#` gabe) |
| `Assignment to constant variable` | `const` bat aldatzen saiatzen ari zara | Erabili `let` |
| `Identifier 'X' has already been declared` | Aldagai bera bi aldiz deklaratu duzu | Kendu bat. `distanciaMarte` eta `consumoPorMillon` deklaratuta datoz |
| `X is not a function` | Funtzioa ez den zerbaiti funtzio gisa deitzen diozu | Berrikusi izena, edo `[i]` falta den |
| `Unexpected token` / `missing )` | Sintaxi-errorea: parentesi, giltza edo komatxo bat falta da | Berrikusi kontsolak adierazten duen lerroa |

- **Sintaxi-errore** batek fitxategiko **ezer** ez exekutatzea eragiten du: ontzia itzalita geratzen da.
- **Exekuzio-errore** batek scripta **lerro horretan** gelditzen du: aurrekoa exekutatu da, hurrengoa ez.

## Errorerik ematen ez duten hutsak

- Ez duzu fitxategia gorde, edo ez duzu orria birkargatu.
- Orriari begiratzen diozu kontsolari beharrean: `console.log`-ek ez du orrian idazten.
- Dokumentu batetik kopiatutako komatxo tipografikoak (“ ”), zuzenen (`"`) ordez.
- Gaizki idatzitako klase-izen bat (`cohete_rojo`): ez du errorerik ematen, baina ez du ezer aldatzen.
- Elementu bat sortu duzu, baina ez duzu `appendChild`-ekin zintzilikatu.

## Txuleta

| Zer nahi dut… | Zer idazten dut… |
|---|---|
| Zerbait kontsolan ikusi | `console.log(x);` |
| Datu bat gorde | `const x = 5;` / `let x = 5;` |
| Mota jakin | `typeof x` |
| Datu bat eskatu (testu gisa iristen da!) | `prompt("...")` |
| Zenbaki bihurtu | `Number(testua)` |
| Zerrenda bat | `const l = ["a", "b"]; l[0]; l.length; l.push("c");` |
| Funtzio bat | `const f = function (a, b) { return a * b; };` |
| Konparatu | `===`, `!==`, `>=`, `<=` |
| Array bat zeharkatu | `for (let i = 0; i < l.length; i++) { ... l[i] ... }` |
| Elementu bat hautatu | `document.getElementById("id")` / `document.querySelector("#id")` |
| Batzuk hautatu | `document.querySelectorAll(".klasea")` |
| Testua aldatu | `elementua.textContent = "..."` |
| Atributu bat aldatu | `elementua.src = "..."` / `elementua.setAttribute("src", "...")` |
| Klase bat jarri edo kendu | `elementua.classList.add("k")` / `.remove("k")` / `.toggle("k")` |
| Estilo bat aldatu | `elementua.style.color = "gold"` |
| Elementu bat sortu eta zintzilikatu | `const e = document.createElement("article"); gurasoa.appendChild(e);` |
| Elementu bat ezabatu | `elementua.remove()` |
