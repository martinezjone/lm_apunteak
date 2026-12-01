# DOMa

Misioaren bigarren zatian panela pizten duzu: ontziaren izena orrian agertzen da, planeta aldatzen da, suziria margotzen da eta tripulazioa ontzira igotzen da. Horretarako, JavaScript-ek orria aldatu behar du.

## Zer da DOMa

Nabigatzaileak HTMLa irakurtzen duenean, **objektu-zuhaitz** bat eraikitzen du: objektu bat etiketa bakoitzeko, bere etiketa gurasoari zintzilikatuta. HTMLtik eta XMLtik ezagutzen duzun zuhaitz bera da. Zuhaitz hori **DOMa** da (*Document Object Model*), eta haren erroa `document` objektua da.

JavaScript-ek zuhaitz hori irakurri eta alda dezake orria erakusten ari den bitartean, eta nabigatzaileak pantaila berehala eguneratzen du.

Egingo duzun ia guztiak eredu bera jarraitzen du:

1. Elementua **hautatu**.
2. **Aldatu** (testua, atributua, klasea, estiloa).
3. Elementua berria bada, orrian **zintzilikatu**.

## Elementu bat hautatu eta haren testua aldatu

`id`-z hautatzeko `getElementById` erabiltzen da:

```html
<h2 id="helmuga">Helmugarik gabe</h2>
```

```js
const izenburua = document.getElementById("helmuga");
izenburua.textContent = "Donostia";
```

- Elementua itzultzen du, edo **`null`** ez badago.
- `id`-a **`#` gabe** doa. Enuntziatu batek `#nombre-nave` dioenean (CSS notazioa), `getElementById`-n `"nombre-nave"` idazten da.
- `textContent` elementuaren testua da: aldagai bat bezala irakurtzen eta esleitzen da.

!!! example "Probatu misioaren kontsolan"
    Ireki `index.html` eta idatzi kontsolan:

    1. `document.getElementById("nombre-nave")`
    2. `document.getElementById("nombre-nave").textContent = "Proba"`: orria berehala aldatzen da.
    3. `document.getElementById("ez-dago")`: `null` itzultzen du.

    Birkargatu orria aldaketak desegiteko.

!!! abstract "Misioan: 1. eta 2. erronkak"
    Idatzi `nombreNave`-ren balioa `#nombre-nave` elementuan, eta `comandante`-rena `#nombre-comandante` elementuan. Erabili lehen zatiko aldagaiak, ez idatzi izenak eskuz.

!!! warning "`Cannot read properties of null`"
    Zati honetako errorerik ohikoena da: `getElementById`-k ez du elementua aurkitu. Berrikusi `id`-a: maiuskulak, marratxoak edo soberan dagoen `#` bat.

## Atributuak, klaseak eta estiloak

### Atributuak

HTML atributuak elementuaren propietate gisa erabiltzen dira:

```js
const argazkia = document.getElementById("argazkia");
argazkia.src = "img/hondartza.jpg";
argazkia.alt = "Kontxako hondartza";
```

Modu orokorra ere badago: `setAttribute("src", "...")` eta `getAttribute("src")`.

### Klaseak

Itxura aldatzeko gomendatutako modua da: arauak CSSan idatzita daude jada, eta JavaScript-ek klasea jarri edo kendu besterik ez du egiten. Horrela, itxura CSSan geratzen da, eta portaera JavaScript-en.

```js
const txartela = document.getElementById("txartela");
txartela.classList.add("nabarmendua");       // klasea gehitzen du
txartela.classList.remove("nabarmendua");    // kentzen du
txartela.classList.toggle("nabarmendua");    // badago, kentzen du; ez badago, jartzen du
```

### Estiloak

Aldaketa txiki baterako, CSS propietate bat zuzenean alda daiteke `style`-rekin:

```js
izenburua.style.color = "tomato";
izenburua.style.backgroundColor = "black";
```

Marratxoa duten CSS propietateak *camelCase*-n idazten dira (`background-color` → `backgroundColor`), eta balioa beti komatxo artean doa.

!!! example "Probatu misioaren kontsolan"
    1. `document.getElementById("cohete").classList.add("cohete-azul")`
    2. `document.getElementById("panel").classList.toggle("luces-on")` hainbat aldiz.
    3. `document.getElementById("titulo-mision").style.color = "tomato"`

!!! abstract "Misioan: 3., 4., 5. eta 6. erronkak"
    - 3. erronka: aldatu `#planeta` irudiaren `src` eta `alt` atributuak. Irudi berria `img/marte.svg` da.
    - 4. erronka: margotu suziria, `#cohete` elementuari klase hauetako bat gehituz: `cohete-rojo`, `cohete-azul`, `cohete-verde` edo `cohete-dorado`.
    - 5. erronka: piztu argiak, `luces-on` klasea `#panel` elementuari gehituz.
    - 6. erronka: aldatu `#titulo-mision` izenburuaren kolorea `style`-rekin.

## Elementuak sortu

JavaScript-ekin sortutako elementu bat **ez da orrian agertzen, orrian dagoen beste bati zintzilikatu arte**. Lau urrats dira:

```js
const zerrenda = document.getElementById("ikasle-zerrenda");

const txartela = document.createElement("article");   // 1. sortu
txartela.textContent = "Ane";                          // 2. bete
txartela.classList.add("ikaslea");                     // 3. klasea eman (diseinurako)
zerrenda.appendChild(txartela);                        // 4. zintzilikatu
```

Elementu bat beste baten barruan sartzeko, lehenengoari zintzilikatzen zaio `appendChild`-ekin:

```js
const izena = document.createElement("h3");
izena.textContent = "Ane";
txartela.appendChild(izena);    // h3-a article-aren barruan
```

Txartel berdin batzuk sortu behar badituzu, sartu urratsak **funtzio** batean eta deitu `for` baten barruan:

```js
const txartelaSortu = function (testua) {
  const txartela = document.createElement("article");
  txartela.textContent = testua;
  txartela.classList.add("ikaslea");
  zerrenda.appendChild(txartela);
};

for (let i = 0; i < ikasleak.length; i++) {
  txartelaSortu(ikasleak[i]);
}
```

!!! note "Eta `innerHTML`?"
    Interneten ikusiko duzu HTMLa testu gisa ere idatz daitekeela `innerHTML`-rekin. Ez dugu erabiltzen: ez da segurua testua erabiltzaileak idazten badu, eta ez dizu erakusten DOMa nola eraikitzen den.

!!! example "Probatu misioaren kontsolan"
    1. Sortu `article` bat izen batekin, eman `astronauta` klasea eta zintzilikatu `document.getElementById("tripulacion")`-ri.
    2. Errepikatu azken lerrorik gabe (`appendChild`): ez da ezer ikusten.

!!! abstract "Misioan: 7. eta 8. erronkak"
    - 7. erronka: sortu astronauta-txartel **bat** (`astronauta` klasea) eta gehitu `#tripulacion` elementuari.
    - 8. erronka: `for` batekin, sortu txartel bat `tripulacion`-eko izen bakoitzeko. 7. erronkakoa utzi baduzu, kendu, errepikatuta ager ez dadin.

## Elementu batzuk hautatu eta ezabatu

`querySelector`-ek eta `querySelectorAll`-ek **CSS hautatzaileekin** hautatzen dute, zure estilo-orrietan erabiltzen dituzun berberekin:

```js
document.querySelector("#menua");          // bat datorren lehena (edo null)
document.querySelectorAll(".abisua");      // bat datozen GUZTIAK
```

`querySelectorAll`-ek **zerrenda** bat itzultzen du, `for`, `[i]` eta `length` erabiliz zeharkatzen dena, array bat bezala.

Orriko elementu bat ezabatzeko `elementua.remove()` erabiltzen da. Batzuk ezabatzeko, zerrenda zeharkatzen da:

```js
const abisuak = document.querySelectorAll(".abisua");
for (let i = 0; i < abisuak.length; i++) {
  abisuak[i].remove();
}
```

!!! warning "Elementu bakoitza ezabatzen da, ez zerrenda"
    `abisuak.remove()`-k `abisuak.remove is not a function` errorea ematen du: zerrendak ez du `remove`-rik, elementu bakoitzak bai.

!!! abstract "Misioan: 9. erronka"
    Kendu paneleko alertak (`alerta` klasea). Erronka honekin 100 puntura iristen zara: sakatu **JAURTI!**

## Egiaztatu ulertu duzula

1. Zer itzultzen du `getElementById`-k `id`-a ez badago?
2. Zer alde dago `classList.add` eta `classList.toggle` artean?
3. Nola idazten da JavaScript-en `font-size` CSS propietatea?
4. `createElement`-ekin sortu berri den elementu bat agertzen al da orrian?
5. Zer alde dago `querySelector` eta `querySelectorAll` artean?

??? note "Erantzunak"
    1. `null`.
    2. `add`-ek beti jartzen du klasea; `toggle`-k ez badago jartzen du, eta badago kentzen du.
    3. `fontSize`.
    4. Ez, `appendChild`-ekin orrian zintzilikatu arte.
    5. `querySelector`-ek bat datorren lehen elementua itzultzen du; `querySelectorAll`-ek, guztiak dituen zerrenda bat.
