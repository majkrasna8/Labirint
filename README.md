# Mazda Drift Labirint

Spletna aplikacija, ki naključno ustvari labirint in ga reši. Pot do cilja se izriše kot asfaltna cesta, po njej pa drifta rdeča Mazda. Cesta za avtom sproti izginja, na tleh ostanejo sledi gum in dim.

Projekt je ena sama datoteka (`labirint-mazda.html`) s HTML, CSS in JavaScriptom. Ne potrebuje knjižnic ali strežnika.

## Zagon

1. Prenesi `labirint-mazda.html`.
2. Odpri datoteko v brskalniku (Chrome, Firefox, Edge).
3. Pritisni **Štart** ali preslednico.

## Upravljanje

| Kontrola | Funkcija |
|---|---|
| **Štart** / `Preslednica` | Izriše cesto in požene vožnjo (po koncu vožnjo ponovi) |
| **Nov labirint** / `N` | Ustvari nov naključni labirint |
| Izbira velikosti | Majhen (12×8), srednji (18×12), velik (26×16) |
| Drsnik hitrost | Najvišja hitrost avta |

## Prikaz (HUD)

- **Čas**: trajanje vožnje
- **Hitrost**: trenutna hitrost v km/h (simulirana)
- **Drift kot**: kot med smerjo avta in smerjo vožnje
- **Drift točke**: seštevek drifta skozi vožnjo (kot × hitrost × čas)

## Kako deluje

### 1. Generiranje labirinta (DFS)
Vsaka celica ima 4 zidove (zgoraj, desno, spodaj, levo). Algoritem začne v prvi celici, naključno izbere še neobiskano sosedo, podre zid med njima in nadaljuje. Ko nima več kam, se po skladu vrne nazaj. Tako nastane popoln labirint, v katerem do vsake celice vodi natanko ena pot.

### 2. Reševanje (BFS)
Iskanje v širino poišče najkrajšo pot od zgornje leve do spodnje desne celice. Za vsako celico si zapomni predhodnika, nato se pot sestavi nazaj od cilja.

### 3. Zglajena pot
Središča celic na poti se povežejo v črto. Na mestih, kjer pot zavije, se oster kot nadomesti s kvadratno Bezierjevo krivuljo, zato so zavoji okrogli. Za vsako točko se izračuna kumulativna dolžina, tako da lahko funkcija `pointAt(s)` vrne položaj na poljubni razdalji `s` vzdolž poti.

### 4. Cesta
Cesta je narisana v več plasteh: senca, bel rob, rdeče-beli robniki, asfalt in črtkana sredinska črta. Med vožnjo se riše samo del od avta do cilja, zato cesta za avtom izginja. `lineDashOffset` poskrbi, da črte ostanejo na mestu.

### 5. Fizika drifta
- **Zaviranje**: avto gleda naprej po poti. Če prihaja zavoj (velika ukrivljenost), upočasni.
- **Drift**: iz ukrivljenosti in hitrosti se izračuna hitrost obračanja. Iz nje sledi kot zdrsa (`slip`), da nos avta kaže v zavoj, zadek pa ga zanese ven.
- **Kontra volan**: sprednja kolesa se obrnejo v nasprotno smer zdrsa.
- **Sledi in dim**: pri večjem kotu se iz zadnjih koles rišejo sledi gum in ustvarjajo delci dima.

### 6. Sloji
| Sloj | Vsebina | Kdaj se riše |
|---|---|---|
| `bgCanvas` | tla, mreža, zidovi, START/CILJ | enkrat ob novem labirintu |
| glavni canvas | cesta, dim, avto | vsak okvir |
| `skidCanvas` | sledi gum | sproti, ostanejo do novega labirinta |

## Stanja aplikacije

```
idle → build → pause → drive → done
```

- `idle`: prikazan je labirint
- `build`: cesta se izrisuje
- `pause`: kratek premor pred štartom
- `drive`: avto vozi, cesta se briše
- `done`: cilj, izpiše se rezultat

## Glavne funkcije

| Funkcija | Opis |
|---|---|
| `generateMaze()` | ustvari labirint z DFS |
| `solveMaze()` | najde pot z BFS |
| `buildPath()` | zgladi pot in izračuna dolžine |
| `pointAt(s)` / `angleAt(s)` | položaj in smer na razdalji `s` |
| `curvature(s)` | ukrivljenost poti |
| `drawBackground()` | nariše statični labirint |
| `drawRoad(a, b)` | nariše cesto med razdaljama `a` in `b` |
| `drawCar()` | nariše Mazdo od zgoraj |
| `updateCar(dt)` | hitrost, drift, sledi, dim |
| `loop()` | glavna animacijska zanka (`requestAnimationFrame`) |

## Tehnologije

- HTML5 Canvas
- CSS (temna tema, rdeča Soul Red)
- JavaScript (brez knjižnic)

## Avtor

Maj, 4. RA, Tehnik računalništva SSI, Elektrotehniška in računalniška šola Nova Gorica
