<div align="center">

# Steamphonic Wind Band

### Conduct the Machine

Een stoommachine die midibestanden speelt als mechanisch harmonieorkest.<br>
Kies een stuk, laad je eigen midi, of pak zelf de dirigeerstok.

**[▶ Speel in je browser](https://lv-alpha.github.io/SteamphonicWindBand/)**

[English](README.en.md)

[![De machine in de hal](docs/overzicht.jpg)](https://lv-alpha.github.io/SteamphonicWindBand/)

</div>

## Wat is dit?

In een oude machinehal staat een orkest zonder muzikanten. Orgelpijpen, koperen bekers, hamers en ventielen spelen elke noot uit een midibestand, terwijl de ponsrol door de machine loopt en een mechanische machinist de maat slaat. Elk onderdeel dat je ziet bewegen, hoort bij een noot die je hoort.

Alles draait in de browser. Er is niets om te installeren.

## Wat kun je doen?

| | |
|---|---|
| ![De mechanische machinist](docs/machinist.jpg) | **Luisteren en kijken**<br>Vlieg vrij door de hal, kies een van de camerastandpunten of laat de regisseur de muziek volgen. |
| ![Dirigeren vanuit eigen ogen](docs/dirigeren.jpg) | **Zelf dirigeren**<br>Het orkest volgt jouw slag. Drie niveaus, echte slagfiguren, een meelopende partituur en een score op tempo, slag en dynamiek. |
| ![De muziekbibliotheek](docs/muziek.jpg) | **Muziek kiezen**<br>35 vrije stukken in vijf genres, of je eigen `.mid` bestand. |
| ![Het slagwerk](docs/slagwerk.jpg) | **Zelf spelen**<br>Bespeel elk instrument met je toetsenbord, muis of vingers. |

De pagina is er in het Nederlands, Engels, Duits en Frans.

## De bezetting

Piccolo, 2 fluiten, hobo, fagot, Es-klarinet, 3 klarinetten, basklarinet, 2 altsaxofoons, tenorsaxofoon, baritonsaxofoon, 4 hoorns, 4 trompetten, 3 trombones, bastrombone, 2 euphoniums, tuba, pauken, buisklokken, klokkenspel en slagwerk.

![Trompetten, saxofoons en trombone](docs/koper.jpg)

De machine speelt niet zomaar mee:

- **Ventielen en schuiven** nemen de grepen en posities aan die bij de toon horen.
- **Pauken** stemmen zichzelf om voordat de nieuwe toon klinkt.
- **De ponsrol** bevat de noten van het stuk dat je hoort.
- **De dirigent** kiest de slagfiguur bij de maatsoort en het tempo, ook bij onregelmatige maten.

## Bediening

| Actie | Toets of muis |
|---|---|
| Draaien, zweven, dichterbij | links slepen, rechts slepen, scrollen |
| Vliegen | `W` `A` `S` `D`, omlaag en omhoog met `Q` en `E` |
| Dirigeren, rechterhand | pijltjestoetsen, volume met `W` `D` harder en `S` `A` zachter |
| Dirigeren, linkerhand | `W` `A` `D` `X`, volume met de pijltjestoetsen |
| Dirigeren op een aanraakscherm | vegen in de richting van de slag |

## Zelf draaien

De pagina haalt geluid en muziek op uit losse bestanden. Daarom werkt dubbelklikken op `index.html` niet; je hebt een kleine lokale server nodig:

```bash
git clone https://github.com/lv-alpha/SteamphonicWindBand.git
cd SteamphonicWindBand
python3 -m http.server 8000
```

Open daarna `http://localhost:8000`. Er is wel internet nodig, want three.js en het lettertype komen van een CDN.

## Hoe zit het in elkaar?

```
index.html   de hele toepassing: scene, geluid, midi, dirigeren en vertalingen
klank/       opnames per instrument (mp3)
stuk/        de 35 stukken: midi, verpakt als json
docs/        afbeeldingen voor deze pagina
```

- **Beeld:** [three.js](https://threejs.org) met WebGL. De machine is volledig in code gebouwd, zonder 3D-modellen of fotomateriaal.
- **Geluid:** Web Audio met echte opnames. Ontbreekt een opname, dan neemt een berekende klank het over.
- **Timing:** elk onderdeel kent zijn noten vooraf en volgt de klok van het geluid. Kan de computer het niet bijhouden, dan wijkt de beeldkwaliteit en niet de maat.

## Bronnen en licenties

- **Blazers, slagwerk:** [VSCO 2 Community Edition](https://github.com/sgossner/VSCO-2-CE), Versilian Studios, [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
- **Saxofoons:** [MTG Solo Saxophones](https://github.com/sfzinstruments/MTG.SoloSax), Music Technology Group, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Bewerkt: ingekort, gestemd en gecomprimeerd.
- **Partituren:** [Mutopia Project](https://www.mutopiaproject.org), [CC0](https://creativecommons.org/publicdomain/zero/1.0/). Voor deze machine geïnstrumenteerd.
- **three.js:** MIT.

<details>
<summary><b>Alle 35 stukken, met dank aan de zetters van Mutopia</b></summary>

| Genre | Stuk | Componist | Gezet door |
|---|---|---|---|
| **Marsen** | The Liberty Bell | John Philip Sousa | Benjamin Bloomfield |
|  | The Stars and Stripes Forever | John Philip Sousa | Benjamin Bloomfield |
|  | King Cotton | John Philip Sousa | Benjamin Bloomfield |
|  | El Capitan | John Philip Sousa | Benjamin Bloomfield |
|  | Hands Across the Sea | John Philip Sousa | Benjamin Bloomfield |
|  | The Gladiator | John Philip Sousa | Benjamin Bloomfield |
|  | Marsch WoO 29 | Ludwig van Beethoven | Stelios Samelis |
| **Ragtime** | Maple Leaf Rag | Scott Joplin | Chris Sawer |
|  | The Entertainer | Scott Joplin | Chris Sawer |
|  | The Easy Winners | Scott Joplin | Tom Harke |
|  | Pineapple Rag | Scott Joplin | Coyau |
|  | Elite Syncopations | Scott Joplin | Benjamin Bloomfield |
|  | Peacherine Rag | Scott Joplin | Antonio Palamà |
|  | Sunflower Slow Drag | Scott Joplin, Scott Hayden | Daniel Škarda |
| **Dansen** | Unter Donner und Blitz | Johann Strauss jr. | Stan Sanderson |
|  | La traviata: Brindisi | Giuseppe Verdi | Alberto Corella |
|  | Wals op. 39 nr. 15 | Johannes Brahms | Brian D. Rude |
|  | Napolitaanse dans uit Het Zwanenmeer | Pjotr Iljitsj Tsjaikovski | Laurence Sardain |
|  | Anitra’s dans uit Peer Gynt | Edvard Grieg | Deborah Lowrey |
|  | Belle qui tiens ma vie | Thoinot Arbeau | Peter Chubb |
|  | Bethena, a Concert Waltz | Scott Joplin | Magnus Lewis-Smith |
| **Klassiek** | In de hal van de bergkoning | Edvard Grieg | Coyau |
|  | Symfonie nr. 5, deel 1 | Ludwig van Beethoven | Stelios Samelis, Johannes Heinecke |
|  | Ouverture Egmont | Ludwig van Beethoven | Stelios Samelis |
|  | Hallelujah uit Messiah | Georg Friedrich Händel | Joshua Koo |
|  | Promenade uit Schilderijen op een tentoonstelling | Modest Moessorgski | Stelios Samelis, Knute Snortum |
|  | Moment musical nr. 3 | Franz Schubert | Claude Chaudron |
|  | Sonata nr. 21 | Johann Pezel | U. Weigelt |
| **Koralen en liederen** | Ein feste Burg ist unser Gott | Maarten Luther | Steve Dunlop |
|  | Stille Nacht | Franz Xaver Gruber | Steve Dunlop |
|  | Adeste fideles | John Francis Wade | Steve Dunlop |
|  | Amazing Grace | New Britain | Steve Dunlop |
|  | Greensleeves | traditioneel, Engeland | Steve Dunlop |
|  | Die Loreley | Friedrich Silcher | Stan Sanderson |
|  | Thaxted | Gustav Holst | Peter Chubb |

</details>
