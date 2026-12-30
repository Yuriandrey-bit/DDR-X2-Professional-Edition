# DDR X2 Professional Edition

An unofficial mod for the US PS2 version of **Dance Dance Revolution X2** (SLUS-21917).

This is more than a song pack: the game's judgments, scoring, grades, Extra Stage and missions were all reworked.

![Song wheel](docs/song-wheel.jpg)

## Download

Get `DDR_X2_Professional_Edition.xdelta` from the [Releases page](../../releases).

It is a patch, not the game. You need your own copy of Dance Dance Revolution X2 (USA) to use it.

## How to install

1. Get a patching tool that supports xdelta3, such as Delta Patcher or xdelta3 itself.
2. Pick your original ISO as the source file and the `.xdelta` as the patch.
3. Apply it to a new file and open the result in your emulator.

With the xdelta3 command line:

```
xdelta3 -d -s "original.iso" DDR_X2_Professional_Edition.xdelta "DDR X2 Professional Edition.iso"
```

The patch only works on this exact dump:

| File | Size | MD5 |
|---|---|---|
| Original ISO (USA) | 1,267,892,224 bytes | `c0c83b2bfb0b3ec4dd69704166a8b524` |
| Patched ISO | 1,569,726,464 bytes | `ed9657327dd4da0266bbb57a4fd38c11` |

Patch file SHA-256: `55f3fa60b7730ead98cbbf15068b38a1a21342d0df5888739279ca957ad7e48c`

## What's new

* **33 new songs:** 32 originals stay, for a total of 65
* **Two new judgments:** FLAWLESS and WICKED, in every mode
* **New grades:** from F all the way up to SSS, plus FAILED
* **New scoring and Full Combo types.** GOOD no longer breaks your combo
* **Extra charts** for some of the original songs
* **Charts up to level 22,** with a recolored difficulty meter: yellow up to 10, orange up to 20, red from 21
* **Color-coded song wheel:** licensed (yellow), regular (white), semi-boss (orange), boss (red) and Super Boss
* **Songs unlock by group,** ending with the Super Bosses
* **Reworked Extra Stage,** now with a third extra stage
* **Revised Dice Master missions,** ending in a boss-only FINAL CHALLENGE

## Judgments

![FLAWLESS judgment](docs/flawless.jpg)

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

![Results screen](docs/results-sss.jpg)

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

### Licensed

| Song | Artist | Levels |
|:-|:-|:-:|
| Andy's Neighborhood | Andy Blythe & Marten Joustra | 5 / 9 / 11 / 16 |
| Churrasquinho | Menos é Mais | 3 / 6 / 12 / - |
| Cities On Flame with Rock & Roll | Blue Öyster Cult | 5 / 7 / 14 / 17 |
| Cliffs Of Dover | Eric Johnson | 6 / 10 / 14 / 17 |
| DOMINO DANCING | Pet Shop Boys | 3 / 5 / 7 / 14 |
| Jessica | The Allman Brothers Band | 5 / 9 / 15 / 17 |
| Summer Madness | Kool & the Gang | 5 / 6 / 12 / 14 |
| The Drift Of Air Ver. 2 | Isamu Ohira | 5 / 10 / 13 / 18 |

### Regular

| Song | Artist | Levels |
|:-|:-|:-:|
| Brazilian Guitar Freaks | Super Jam | 5 / 8 / 11 / 15 |
| Charge | Gex | 5 / 9 / 14 / 17 |
| COTTON-EYE JOE | REDNEX | 3 / 5 / 7 / 15 |
| DON'T CLOCK ME | POPULA DEMAND feat. THE GET FRESH GIRLS | 2 / 4 / 6 / 13 |
| GET UP'N MOVE | S & K | 3 / 5 / 7 / 15 |
| Konoko no nanatsu no oiwaini | Asaki | 7 / 10 / 14 / - |
| Let It Drift | The1FS | 5 / 8 / 13 / 15 |
| LOVE IS THE POWER -Re:born- | NM | 6 / 7 / 10 / 16 |
| MAKE A JAM! | U1 | 5 / 7 / 9 / 15 |
| PUT YOUR FAITH IN ME (DA's Twinkly Disco Remix) | UZI-LAY | 5 / 8 / 13 / - |
| Requiem | Juno | 5 / 8 / 12 / - |
| SAINT GOES MARCHING (REMIX) | THE SAINT | 6 / 8 / 12 / 16 |
| Trim | kobo | 6 / 10 / 16 / - |
| TUBTHUMPING | CHUMBAWAMBA | 4 / 7 / 10 / 13 |
| Zodiac | Banzai | 3 / 7 / 10 / 14 |

### Semi-boss

| Song | Artist | Levels |
|:-|:-|:-:|
| Aleph-0 | LeaF & Optie | 9 / 11 / 14 / 17 |
| Concertino in Blue | Hirofumi Sasaki | 7 / 14 / 17 / 17 |
| Healing Vision (Angelic mix) | 2MB | 4 / 8 / 13 / 15 |
| PARANOiA (kskst mix) | 180 | 9 / 13 / 17 / - |
| Universal Mind | Liquid Tension Experiment | 5 / 8 / 12 / 17 |

### Boss

| Song | Artist | Levels |
|:-|:-|:-:|
| ENDYMION | fallen shepherd ft. RabbiTon Strings | 13 / 16 / 18 / 19 |
| Mcroll'd | Ronald McDonald | 9 / 13 / 17 / 20 |
| PARANOiA Revolution | CLIMAX of MAXX 360 | 10 / 14 / 18 / 19 |

### Super Boss

| Song | Artist | Levels |
|:-|:-|:-:|
| Involuntary Suicide | Putrid Pile | 8 / 13 / 17 / 21 |
| Trip To | Warmen | 9 / 14 / 18 / 22 |

## FINAL CHALLENGE

The last Dice Master mission is a run of boss songs on Challenge, with 10 lives per song and Trip To at the end.

![FINAL CHALLENGE on the Dice Master map](docs/final-challenge-map.jpg)

![FINAL CHALLENGE gameplay](docs/final-challenge.jpg)

## Notes

* Tested on PCSX2 (PC) and ARMSX2 (Android). Not tested on a real PS2 yet.
* Some charts come from the StepMania community and Guitar Hero. Thanks to all the original charters.
* This is a free fan project, not affiliated with Konami or Sony.
