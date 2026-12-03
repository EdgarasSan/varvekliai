# Varvekliai ant uolų

Žiemiškas 2D platformeris naršyklėje. Grinčas apkalė uolas aštriais varvekliais: kai veikėjas prie jų priartėja, varveklis sudreba ir po sekundės nukrenta. Reikia prabėgti po uolomis iki vėliavos ir neprarasti visų gyvybių.

## Kaip paleisti

Atsidaryk `varvekliai.html` bet kurioje naršyklėje. Nieko diegti nereikia, viskas yra viename faile.

Jei nori žaidimą paskelbti per GitHub Pages, failą pervadink į `index.html` ir repozitorijos nustatymuose įjunk **Settings → Pages**.

## Valdymas

| Veiksmas | Klaviatūra | Telefone |
|---|---|---|
| Bėgti | `←` `→` arba `A` `D` | ◀ ▶ mygtukai |
| Šokti | `Tarpas`, `↑` arba `W` | ▲ mygtukas |
| Pradėti iš naujo | `R` | – |

Veikėjas turi 3 gyvybes. Pataikęs varveklis atima vieną, o po smūgio veikėjas trumpai mirksi ir tuo metu yra nepažeidžiamas.

## Kaip veikia varvekliai

Kiekvienas varveklis yra vienoje iš šių būsenų (`c.st`):

| Būsena | Kas vyksta |
|---|---|
| `idle` | Ramiai kabo. Pereina į `shake`, kai veikėjas yra arčiau nei **aptikimo atstumas** ir po varvekliu. |
| `shake` | Dreba vis stipriau, aplink švyti geltonas kontūras, byra sniegas. Po **drebėjimo laiko** (pagal nutylėjimą 1 s) pereina į `fall`. |
| `fall` | Krenta su gravitacija. Pataikęs į veikėją atima gyvybę, o atsitrenkęs į žemę ar uolą sudūžta į šukes. |
| `gone` | Sudužęs, nematomas. Po 3,5 s pereina į `grow`. |
| `grow` | Per 1,2 s vėl užauga ir grįžta į `idle`. |

Visa ši logika yra funkcijoje `update()`.

## Nustatymai

Po žaidimo langu yra du slankikliai, kuriais galima keisti žaidimo sunkumą:

- **Aptikimo atstumas**: 30–220 px, pagal nutylėjimą 90 px.
- **Drebėjimas prieš kritimą**: 0,3–2 s, pagal nutylėjimą 1 s.

Kode jie saugomi objekte `cfg` (`cfg.range`, `cfg.delay`).

## Kaip keisti lygį

Uolos aprašytos masyve `rocks`. Kiekviena uola yra `{x, y, w, h}`:

- Uolos, kurių `y` mažesnis nei 300, kabo ore, ir po jomis automatiškai sukuriami varvekliai (maždaug vienas kas 46 px pločio).
- Žemesnės uolos yra rieduliai ant žemės, per kuriuos reikia peršokti.

Kitos konstantos: `WORLD` – lygio ilgis, `GOAL` – vėliavos vieta, `GROUND` – žemės aukštis.

## Technologijos

Tik HTML, CSS ir JavaScript, piešiama ant `<canvas>`. Jokių bibliotekų ar priklausomybių.
