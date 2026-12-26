<div align="center">

# Steamphonic Wind Band

### Conduct the Machine

A steam engine that plays MIDI files as a mechanical wind band.<br>
Pick a piece, load your own MIDI file, or take the baton yourself.

**[▶ Play in your browser](https://lv-alpha.github.io/SteamphonicWindBand/)**

[Nederlands](README.md)

[![The machine in its hall](docs/overzicht.jpg)](https://lv-alpha.github.io/SteamphonicWindBand/)

</div>

## What is this?

In an old engine hall stands a band without musicians. Organ pipes, brass bells, mallets and valves play every note of a MIDI file, while a punched paper roll feeds through the machine and a mechanical machinist beats time. Every part you see moving belongs to a note you hear.

It all runs in the browser. There is nothing to install.

## What can you do?

| | |
|---|---|
| ![The mechanical machinist](docs/machinist.jpg) | **Watch and listen**<br>Fly freely through the hall, pick a camera view, or let the director follow the music. |
| ![Conducting in first person](docs/dirigeren.jpg) | **Conduct**<br>The band follows your beat. Three levels, real beat patterns, a scrolling score, and points for tempo, pattern and dynamics. |
| ![The music library](docs/muziek.jpg) | **Choose music**<br>35 free pieces in five genres, or your own `.mid` file. |
| ![The percussion](docs/slagwerk.jpg) | **Play it yourself**<br>Play any instrument with your keyboard, mouse or fingers. |

The page is available in Dutch, English, German and French. The screenshots show the Dutch version.

## The band

Piccolo, 2 flutes, oboe, bassoon, E♭ clarinet, 3 clarinets, bass clarinet, 2 alto saxophones, tenor saxophone, baritone saxophone, 4 horns, 4 trumpets, 3 trombones, bass trombone, 2 euphoniums, tuba, timpani, tubular bells, glockenspiel and percussion.

![Trumpets, saxophones and trombone](docs/koper.jpg)

The machine does more than wave along:

- **Valves and slides** take the fingerings and positions that belong to the note.
- **Timpani** retune themselves before the new note sounds.
- **The paper roll** holds the notes of the piece you hear.
- **The conductor** picks the beat pattern for the time signature and tempo, irregular bars included.

## Controls

| Action | Key or mouse |
|---|---|
| Rotate, float, move closer | drag left, drag right, scroll |
| Fly | `W` `A` `S` `D`, down and up with `Q` and `E` |
| Conduct, right hand | arrow keys, volume with `W` `D` louder and `S` `A` softer |
| Conduct, left hand | `W` `A` `D` `X`, volume with the arrow keys |
| Conduct on a touch screen | swipe in the direction of the beat |

## Run it yourself

The page loads its sounds and music from separate files, so double-clicking `index.html` will not work. You need a small local server:

```bash
git clone https://github.com/lv-alpha/SteamphonicWindBand.git
cd SteamphonicWindBand
python3 -m http.server 8000
```

Then open `http://localhost:8000`. You do need an internet connection, because three.js and the typeface come from a CDN.

## How it is put together

```
index.html   the whole application: scene, sound, MIDI, conducting and translations
klank/       recordings per instrument (mp3)
stuk/        the 35 pieces: MIDI wrapped in JSON
docs/        images for this page
```

- **Graphics:** [three.js](https://threejs.org) with WebGL. The machine is built entirely in code, without 3D models or photographs.
- **Sound:** Web Audio with real recordings. If a recording is missing, a synthesised sound takes over.
- **Timing:** every part knows its notes in advance and follows the audio clock. If the computer cannot keep up, image quality gives way, not the beat.

## Sources and licences

- **Winds and percussion:** [VSCO 2 Community Edition](https://github.com/sgossner/VSCO-2-CE), Versilian Studios, [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
- **Saxophones:** [MTG Solo Saxophones](https://github.com/sfzinstruments/MTG.SoloSax), Music Technology Group, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Modified: trimmed, tuned and compressed.
- **Scores:** [Mutopia Project](https://www.mutopiaproject.org), [CC0](https://creativecommons.org/publicdomain/zero/1.0/). Orchestrated for this machine.
- **three.js:** MIT.

<details>
<summary><b>All 35 pieces, with thanks to the Mutopia typesetters</b></summary>

| Genre | Piece | Composer | Typeset by |
|---|---|---|---|
| **Marches** | The Liberty Bell | John Philip Sousa | Benjamin Bloomfield |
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
| **Dances** | Unter Donner und Blitz | Johann Strauss jr. | Stan Sanderson |
|  | La traviata: Brindisi | Giuseppe Verdi | Alberto Corella |
|  | Waltz, Op. 39 No. 15 | Johannes Brahms | Brian D. Rude |
|  | Neapolitan Dance from Swan Lake | Pyotr Ilyich Tchaikovsky | Laurence Sardain |
|  | Anitra’s Dance from Peer Gynt | Edvard Grieg | Deborah Lowrey |
|  | Belle qui tiens ma vie | Thoinot Arbeau | Peter Chubb |
|  | Bethena, a Concert Waltz | Scott Joplin | Magnus Lewis-Smith |
| **Classical** | In the Hall of the Mountain King | Edvard Grieg | Coyau |
|  | Symphony No. 5, 1st movement | Ludwig van Beethoven | Stelios Samelis, Johannes Heinecke |
|  | Egmont Overture | Ludwig van Beethoven | Stelios Samelis |
|  | Hallelujah from Messiah | Georg Friedrich Händel | Joshua Koo |
|  | Promenade from Pictures at an Exhibition | Modest Mussorgsky | Stelios Samelis, Knute Snortum |
|  | Moment musical No. 3 | Franz Schubert | Claude Chaudron |
|  | Sonata No. 21 | Johann Pezel | U. Weigelt |
| **Hymns and songs** | Ein feste Burg ist unser Gott | Martin Luther | Steve Dunlop |
|  | Stille Nacht | Franz Xaver Gruber | Steve Dunlop |
|  | Adeste fideles | John Francis Wade | Steve Dunlop |
|  | Amazing Grace | New Britain | Steve Dunlop |
|  | Greensleeves | traditional, England | Steve Dunlop |
|  | Die Loreley | Friedrich Silcher | Stan Sanderson |
|  | Thaxted | Gustav Holst | Peter Chubb |

</details>
