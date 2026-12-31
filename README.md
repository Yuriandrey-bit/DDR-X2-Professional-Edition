# DDR X2 Professional Edition

An unofficial mod for the US PS2 version of **Dance Dance Revolution X2** (SLUS-21917).

It keeps the original song list and reworks how the game plays: judgments, scoring, grades, Extra Stage and missions. Only two songs were added, **PARANOiA Revolution** and **Mcroll'd**.

![PARANOiA Revolution gameplay](docs/gameplay.jpg)

## Download

Get `DDR_X2_Professional_Edition_Original_Songs.xdelta` from the [Releases page](../../releases).

It is a patch, not the game. You need your own copy of Dance Dance Revolution X2 (USA) to use it.

## How to install

1. Get a patching tool that supports xdelta3, such as Delta Patcher or xdelta3 itself.
2. Pick your original ISO as the source file and the `.xdelta` as the patch.
3. Apply it to a new file and open the result in your emulator.

With the xdelta3 command line:

```
xdelta3 -d -B 67108864 -s "original.iso" DDR_X2_Professional_Edition_Original_Songs.xdelta "DDR X2 Professional Edition.iso"
```

The patch only works on this exact dump:

| File | Size | MD5 |
|---|---|---|
| Original ISO (USA) | 1,267,892,224 bytes | `c0c83b2bfb0b3ec4dd69704166a8b524` |
| Patched ISO | 1,349,464,064 bytes | `aa4784e5432d476f88fc5db461fba468` |

Patch file SHA-256: `af30450a64f85da5c3067147b0848627ab763d14116a993cc005b7fb1e758199`

## What's new

* **Two new judgments:** FLAWLESS and WICKED, in every mode
* **New grades:** from F all the way up to SSS, plus FAILED
* **New scoring and Full Combo types.** GOOD no longer breaks your combo
* **Two new boss songs:** PARANOiA Revolution and Mcroll'd, for a total of 62 songs
* **New charts** for nine of the original songs
* **Recolored difficulty meter:** yellow up to 10, orange from 11 to 20
* **Color-coded song wheel:** licensed (yellow), regular (white), semi-boss (orange) and boss (red)
* **Songs unlock by group,** with Mcroll'd as the last one
* **Extra Stage** now includes Mcroll'd
* **Revised Dice Master missions,** ending in a FINAL CHALLENGE made of boss and semi-boss songs

## Judgments

FLAWLESS is tighter than MARVELOUS. WICKED sits between PERFECT and GREAT.

The maximum score is 1,000,000, split evenly across all steps and freezes.

| Judgment | Value per step |
|:-|:-|
| FLAWLESS | Full value |
| MARVELOUS | Full value - 2 points |
| PERFECT | Full value - 20 points |
| WICKED | Full value - 200 points |
| GREAT | 50% - 10 points |
| GOOD | 20% - 10 points |
| ALMOST | 1% - 10 points |
| BOO / Miss | 0 |
| O.K. (freeze) | Full value |
| N.G. (freeze) | 0 |

## Grades

![Results screen](docs/results.jpg)

*Screenshot taken with autoplay.*

| Grade | Minimum score |
|:-|:-|
| SSS | 999,990 |
| SS | 999,900 |
| S | 999,000 |
| AAA | 988,000 |
| AA | 950,000 |
| A+ | 900,000 |
| A | 840,000 |
| B | 760,000 |
| C | 660,000 |
| D | 500,000 |
| E | 300,000 |
| F | Below 300,000 |
| FAILED | Song failed |

## New songs

Levels are for Single: Basic / Difficult / Expert / Challenge.

| Song | Artist | Levels |
|:-|:-|:-:|
| PARANOiA Revolution | CLIMAX of MAXX 360 | 10 / 14 / 18 / 19 |
| Mcroll'd | Ronald McDonald | 9 / 13 / 17 / 20 |

## New charts for original songs

| Song | Chart (Single) |
|:-|:-|
| Dance Dance Revolution | Challenge 16 |
| DEAD END ("GROOVE RADAR" Special) | Beginner 3, Basic 6, Difficult 10, Expert 15 |
| Dream On Dreamer | Challenge 12 |
| ICE ICE BABY | Challenge 13 |
| La Camisa Negra | Challenge 15 |
| Let the beat hit em! (CLASSIC R&B STYLE) | Challenge 14 |
| Ubertreffen | Challenge 18 |
| What Will Come of Me | Challenge 16 |
| You Got It (The Right Stuff) | Challenge 10 |

## Boss and semi-boss songs

* **Boss:** DEAD END, Mcroll'd, PARANOiA Revolution, Pluto The First
* **Semi-boss:** Dance Dance Revolution, KIMONO PRINCESS, La Señorita Virtual, roppongi EVOLVED, Ubertreffen, What Will Come of Me

## FINAL CHALLENGE

The last Dice Master mission is a run of seven songs on Challenge, in this order:

1. Dance Dance Revolution
2. What Will Come of Me
3. Ubertreffen
4. DEAD END
5. Pluto The First
6. PARANOiA Revolution
7. Mcroll'd

![FINAL CHALLENGE on the Dice Master map](docs/final-challenge-map.jpg)

## Notes

* Tested on PCSX2 (PC). Not tested on a real PS2 yet.
* "Do You Know (The Ping Pong Song)" plays without its background video.
* Some charts come from the StepMania community. Thanks to all the original charters.
* This is a free fan project, not affiliated with Konami or Sony.
