# Lengoaia

Misioaren lehen zatian ontziaren datuak prestatzen dituzu: izena, erregaia, tripulazioa eta kalkuluak. Dena **kontsolan** eta **ontziko ordenagailuan** ikusten da; orria oraindik ez da aldatzen.

Apunte hauetako adibideek beste kasu bat erabiltzen dute (autobusez egindako txango bat), kodea misiora egokitu behar izan dezazun, ez kopiatu.

## JavaScript orri batean

JavaScript kodea aparteko fitxategi batean doa, eta `<head>`-etik lotzen da, `defer`-ekin:

```html
<head>
  <meta charset="UTF-8">
  <title>Nire orria</title>
  <script src="script.js" defer></script>
</head>
```

`defer`-ek scripta **nabigatzaileak HTML osoa irakurri ondoren** exekutatzea eragiten du. Horrela, kodeak orriko elementu bat bilatzen duenean, elementu hori badago. `defer` duten script bat baino gehiago badaude, agertzen diren ordenan exekutatzen dira.

!!! warning "`defer` gabe, `<head>`-eko scriptak huts egiten du"
    `defer` gabe, scripta `<body>`-a egon aurretik exekutatzen da: elementu bat hautatzen saiatzen bada, `null` jasotzen du, eta kontsolan `Cannot read properties of null` agertzen da.

Ez dago `main`-ik ezta konpilaziorik ere: nabigatzaileak fitxategia goitik behera irakurtzen du eta lerro bakoitza exekutatzen du.

### Kontsola

**F12**-rekin irekitzen da (*Kontsola* fitxa), eta zure tresna nagusia da:

- `console.log(x)`-ek kontsolan idazten du, Javako `System.out.println`-ek bezala. Ez du orrian idazten.
- Erroreak gorriz agertzen dira, fitxategiarekin eta lerroarekin.
- JavaScript zuzenean idatz dezakezu, eta emaitza berehala ikusi.

Amaierako `;` aukerakoa da, baina beti jartzen dugu. Maiuskulak eta minuskulak bereizten dira, eta iruzkinak Javan bezala idazten dira: `//` eta `/* */`.

!!! example "Probatu kontsolan"
    1. `console.log("kaixo")`
    2. `2 + 3`
    3. `console.log(kaixo)` (komatxorik gabe). Irakurri errorea.

!!! abstract "Misioan: abian jarri"
    Ireki `index.html` eta `script.js`. 1. saioko iruzkinaren azpian, idatzi `console.log` bat mezu batekin. Gorde, birkargatu eta egiaztatu kontsolan agertzen dela. Ez du punturik ematen, baina gorde → birkargatu → kontsola zikloak funtzionatzen duela baieztatzen du.

## Aldagaiak eta motak

JavaScript-en ez da mota idazten: ez dago `int`-ik ezta `String`-ik ere. Mota **balioak** du, ez aldagaiak.

```js
const helmuga = "Donostia";
let eserlekuak = 55;
```

- **`const`**: ezin da berriro esleitu (Javako `final` bezala).
- **`let`**: berriro esleitu daiteke.
- **`var`**: modu zaharra. Ez dugu erabiltzen.

Araua: **hasi `const`-ekin; balioa aldatu behar baduzu, `let`.**

| Mota | Adibidea | Xehetasuna |
|---|---|---|
| `string` | `"Donostia"`, `'Donostia'` | Komatxo bakunak edo bikoitzak, berdin da |
| `number` | `55`, `3.5` | Mota bakarra osoentzat eta hamartarrentzat |
| `boolean` | `true`, `false` | |
| `undefined` | | Baliorik ez duen aldagai baten balioa |
| `null` | | Nahita jarritako balio-eza |

`typeof`-ek balio baten mota esaten du:

```js
console.log(typeof "55");   // "string"
console.log(typeof 55);     // "number"
```

`let` aldagai batek mota alda dezake (`let x = 5; x = "kaixo";`), eta ez dago konpiladorerik abisatzeko: zuk zaindu behar duzu mota.

!!! example "Probatu kontsolan"
    1. `let x = 10; typeof x` eta gero `x = "hamar"; typeof x`
    2. `const y = 5; y = 6;` Irakurri errorea.
    3. `"5" + 3` eta `5 + 3`

!!! abstract "Misioan: 1. eta 2. erronkak"
    Deklaratu `nombreNave` (testua) eta erakutsi `console.log`-ekin. Deklaratu `combustible` litro kopuru batekin. Ontziko ordenagailuan, `combustible`-k `number` gisa agertu behar du, ez `string` gisa.

## Arrayak

```js
const ikasleak = ["Ane", "Iker", "Nora"];
console.log(ikasleak[0]);        // "Ane"
console.log(ikasleak.length);    // 3  (propietatea: parentesirik GABE)
```

Javarekiko aldeak:

- Ez da tamainarik ezta motarik deklaratzen, eta berez hazten dira.
- Barrutitik kanpo ez dago salbuespenik: `ikasleak[10]`-ek `undefined` itzultzen du.
- `const`-ek ez du edukia izozten: `const` array bati elementuak gehi dakizkioke; ezin dena da beste array bat esleitu.

Elementuak gehitzeko eta kentzeko:

| Metodoa | Zer egiten du | Zer itzultzen du |
|---|---|---|
| `push(x)` | `x` amaieran gehitzen du | Luzera berria |
| `pop()` | Azkena kentzen du | Kendutako elementua |

```js
ikasleak.push("Jon");            // ["Ane", "Iker", "Nora", "Jon"]
const azkena = ikasleak.pop();   // "Jon" kentzen du eta itzultzen du
```

### Hasieran edo erdian

**Hasieran** lan egiteko, `push` eta `pop`-en baliokideak diren bi metodo daude:

| Metodoa | Zer egiten du | Zer itzultzen du |
|---|---|---|
| `unshift(x)` | `x` hasieran gehitzen du | Luzera berria |
| `shift()` | Lehena kentzen du | Kendutako elementua |

```js
const ikasleak = ["Ane", "Iker", "Nora"];
ikasleak.unshift("Jon");              // ["Jon", "Ane", "Iker", "Nora"]
const lehena = ikasleak.shift();      // "Jon" kentzen du eta itzultzen du
```

**Edozein posiziotan** aritzeko `splice(posizioa, zenbatKendu, ...berriak)` erabiltzen da:

```js
const ikasleak = ["Ane", "Iker", "Nora"];

// Txertatu: 1. posizioan, 0 kendu eta "Jon" sartu
ikasleak.splice(1, 0, "Jon");    // ["Ane", "Jon", "Iker", "Nora"]

// Kendu: 2. posizioan (orain "Iker" dago), 1 kendu
ikasleak.splice(2, 1);           // ["Ane", "Jon", "Nora"]

// Ordeztu: 0. posizioan ("Ane"), 1 kendu eta "Maite" sartu
ikasleak.splice(0, 1, "Maite");  // ["Maite", "Jon", "Nora"]
```

Gogoratu posizioak 0tik hasten direla, eta `splice` bakoitzak aurrekoak utzi duen arrayaren gainean lan egiten duela.

`splice`-k kendutako elementuak dituen **array** bat itzultzen du (adibidean `["Iker"]`), ez elementua bakarrik.

Balioa badakizu baina posizioa ez, `indexOf`-ek ematen dizu (edo `-1`, ez badago):

```js
const pos = ikasleak.indexOf("Jon");   // 1
ikasleak.splice(pos, 1);               // "Jon" kentzen du
```

!!! note "Misioan `push` bakarrik behar duzu"
    Gainerakoa badagoela jakiteko da, eta interneteko adibideetan ikusten duzunean ezagutzeko.

!!! example "Probatu kontsolan"
    1. `const zerrenda = ["a", "b", "c"]; zerrenda[10]`
    2. `zerrenda.push("d")`: begiratu zer itzultzen duen eta nola geratzen den `zerrenda`.
    3. `zerrenda = []` (errorea) eta `zerrenda.push("e")` (zuzena).

!!! abstract "Misioan: 3. erronka"
    Deklaratu `tripulacion`, gutxienez 3 izen dituen array bat. Jarri nahi dituzun izenak: gero orrian agertuko dira.

## Erabiltzaileari datuak eskatu

`prompt("galdera")`-k leiho bat irekitzen du erabiltzaileari datuak eskatzeko.

!!! note "`prompt()`-en emaitza"
    - **Onartu** sakatuz gero, `string` bat itzultzen du. `20` idazten baduzu, `"20"` jasoko duzu. Ezer idatzi gabe onartzen baduzu, `""` jasoko duzu.
    - **Utzi** sakatuz gero, `null` itzultzen du.

Eta hemen dago JavaScript-eko tranparik garrantzitsuena: **`+`-k, testu batekin, kateatu egiten du**.

```js
console.log(30 + 20);        // 50
console.log("30" + "20");    // "3020"
console.log("5" + 3);        // "53"
console.log("5" * 3);        // 15   (*, - eta / eragileek zenbakira bihurtzen dute)
```

Testu bat zenbaki bihurtzeko `Number()` erabiltzen da. Ezin badu bihurtu, `NaN` itzultzen du (*Not a Number*, eta, bitxia bada ere, `number` motakoa da):

```js
const gehiago = prompt("Zenbat pertsona gehiago datoz?");   // 5 idazten da
const guztira = eserlekuak + Number(gehiago);               // 60
Number("kaixo");                                            // NaN
```

!!! note "Sarrera egiaztatu zenbakira bihurtu aurretik"
    `Number(null)` eta `Number("")` bihurketek `0` ematen dute. Sarrera bertan behera utzi den edo hutsik dagoen jakiteko, egiaztatu `gehiago === null` edo `gehiago === ""` `Number()` erabili aurretik.

!!! example "Probatu kontsolan"
    Intro sakatu aurretik, **pentsatu zer aterako den**:

    1. `"400" + "100"` eta `400 + 100`
    2. `"10" - 2` eta `"10" + 2`
    3. `Number("25")`, `Number("kaixo")` eta `typeof NaN`

!!! abstract "Misioan: 4. eta 5. erronkak"
    Eskatu `prompt`-ekin komandantearen izena (`comandante`). Eskatu litro gehigarriak ere (`extra`), eta kalkulatu `combustibleTotal`, `combustible` eta `extra` batuz. Ontziko ordenagailuan, `extra` `string` gisa agertuko da, eta `combustibleTotal`-ek `number` gisa agertu behar du. `"400100"` bezalako zerbait ikusten baduzu, `Number()` falta zaizu.

!!! tip "`prompt`-ak birkargatzen duzun bakoitzean agertzen dira"
    Erantzuteaz nekatzen zarenean (bigarren zatian), jarri iruzkin gisa eta idatzi balio finko bat. Irabazitako puntuak ez dira galtzen:
    ```js
    // const comandante = prompt("...");
    const comandante = "Maialen";
    ```

## Funtzioak

JavaScript-en funtzioak **balioak** dira: aldagai batean gorde daitezke. Ikastaroan honela idazten ditugu:

```js
const prezioaKalkulatu = function (km, kmPrezioa) {
  return km * kmPrezioa;
};

console.log(prezioaKalkulatu(100, 1.5));   // 150
```

- Parametroek ez dute motarik, ezta emaitzak ere.
- `return` gabe, funtzioak `undefined` itzultzen du.
- **Parentesiekin exekutatzen da; parentesirik gabe funtzioa bera da.** `prezioaKalkulatu` eta `prezioaKalkulatu(100, 1.5)` gauza desberdinak dira.
- `const` batean gordeta dagoenez, **bere lerrotik aurrera** bakarrik existitzen da: lehenago deitzen badiozu, errorea ematen du.
- Funtzioaren barruan deklaratutako aldagaiak lokalak dira.

!!! example "Probatu kontsolan"
    1. `const agurtu = function (izena) { return "Kaixo, " + izena; };` eta gero `agurtu("Ane")`
    2. Idatzi `agurtu` parentesirik gabe.

!!! abstract "Misioan: 6. erronka"
    Sortu `calcularCombustible(distancia, consumo)` funtzioa, distantzia kontsumoarekin biderkatuta itzultzen duena. Probatzeko, erakutsi `calcularCombustible(225, 2)` `console.log`-ekin: `450` eman behar du.

## Baldintzak eta konparazioak

`if`/`else` Javan bezalakoa da. Aldatzen dena berdintasunaren konparazioa da:

```js
console.log(5 == "5");     // true   (==-k motak bihurtzen ditu konparatu aurretik)
console.log(5 === "5");    // false  (===-k balioa ETA mota konparatzen ditu)
console.log(0 == "");      // true   (ustekabea)
```

Araua: **erabili beti `===` eta `!==`**.

Baldintza batean, `0`, `""`, `NaN`, `null`, `undefined` eta `false` faltsutzat hartzen dira.

```js
let tokiaDago;
if (guztira <= eserlekuak) {
  tokiaDago = true;
} else {
  tokiaDago = false;
}
```

!!! example "Probatu kontsolan"
    `5 === "5"`, `5 == "5"`, `0 == ""`, `null == undefined`

!!! abstract "Misioan: 7. erronka"
    Sortu `puedeDespegar` `if` batekin: `true` izan behar du `combustibleTotal` Martera iristeko behar den erregaia baino handiagoa edo berdina bada. Behar den hori zure funtzioarekin eta `script.js`-ren hasieran datozen datuekin kalkulatzen duzu: `distanciaMarte` eta `consumoPorMillon`. Ez deklaratu berriro.

## `for` begizta arrayekin

`for` klasikoa **Javan bezalakoa** da. Array bat zeharkatzeko `length` erabiltzen da:

```js
for (let i = 0; i < ikasleak.length; i++) {
  console.log((i + 1) + ". ikaslea: " + ikasleak[i]);
}
```

Kontuz parentesiekin: `"Ikaslea " + i + 1` idazten baduzu, kateatu egiten du eta `Ikaslea 01` idazten du. `"Ikaslea " + (i + 1)` idatzi behar da.

!!! example "Probatu kontsolan"
    1. 1etik 10era erakusten duen `for` bat.
    2. Array bat zeharkatzean, aldatu `<` `<=`-gatik eta begiratu amaierako `undefined`-ari.

!!! abstract "Misioan: 8. erronka"
    Sortu `mostrarTripulacion()` funtzioa, `tripulacion`-eko izen bakoitza kontsolan `for` batekin erakusten duena. Gero, **deitu** funtzioari emaitza ikusteko. Erronka honekin lehen zatia amaitzen duzu.

## Egiaztatu ulertu duzula

1. Zein mota du `"400"`-k? Eta `400`-ek?
2. Zergatik egin daiteke `push` `const`-ekin deklaratutako array batean?
3. Zer ematen dute `"3" + 4`-k eta `"3" * 4`-k?
4. Zer alde dago `f` eta `f()` artean?
5. Zer idazten du `"Ikaslea " + 0 + 1`-ek?

??? note "Erantzunak"
    1. `string` eta `number`.
    2. `const`-ek aldagaia berriro esleitzea bakarrik eragozten duelako, ez haren edukia aldatzea.
    3. `"34"` eta `12`.
    4. `f` funtzioa da; `f()`-k exekutatu egiten du.
    5. `"Ikaslea 01"`: testu bat dagoenez, `+`-k kateatu egiten du.
