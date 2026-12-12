# Where the tunes and paintings of `levels.json` come from

Every tune here is free for everyone to use: its writer died more than 70 years ago and the app plays the notes itself. Every painting too: its painter died more than 70 years ago. The lines in `art` are our own drawing after the painting, set by eye over the photo with `tools/overlay.js`. The photo in `photos/` is a second, separate thing: a small re-encoded copy of a file that Wikimedia Commons marks public domain.

The photos: asked from the Commons API (`prop=imageinfo`, `iiurlwidth=960`), the 960 px copy downloaded on 2026-12-12, then `sips -s format jpeg -s formatOptions 55 -Z 560` (quality lowered where the file came out over 60 000 bytes). `fit` is `[x, y, w, h]` in units of the picture square: where the photo lies under the lines.

## mountain-king: Hall of the Mountain King (Grieg, died 1907)

| | |
|---|---|
| Notes | unchanged (published before this file was written) |
| Painting | The Scream, Edvard Munch (died 1944), 1893, National Gallery of Norway (Nasjonalmuseet), Oslo |
| File page | https://commons.wikimedia.org/wiki/File:Edvard_Munch,_1893,_The_Scream,_oil,_tempera_and_pastel_on_cardboard,_91_x_73_cm,_National_Gallery_of_Norway.jpg |
| Licence line | Public domain |
| Our file | `photos/mountain-king.jpg`, 451 x 560 px, quality 55 |
| Fit | `[-0.01, -0.12, 1.02, 1.2665]`: wider than the square, because the lines (published as they are) reach from 0 to 0.98 across; set by eye so the face of the figure lies under the drawn head and the bands of the sky under the drawn sky |

## swan-lake: Swan Lake (Tchaikovsky, died 1893)

| | |
|---|---|
| Notes | the swan theme, Act 2 No. 10 (Scène), oboe, in B minor: sections A (8 bars), B (9 bars) and C (8 bars, the same theme an octave lower, with A sharp in bars 3 and 7) |
| Checked against | the LilyPond source on Wikimedia Commons, `File:Theme lac des cygnes hautbois.svg` (https://commons.wikimedia.org/wiki/File:Theme_lac_des_cygnes_hautbois.svg), read on 2026-12-12. Every note and length is as there. The tune ends on the half note B of the last bar of C: the rest and the upbeat to the next part after it are left out |
| Lengths | an eighth is 4 steps (`unit` 2, `len` 2), so a bar of 4/4 is two bars of the game |
| Chords | one root each half bar (`chordLen` 16), our own reading of the harmony from the melody (B minor, G, F sharp; in B: A, D, G, C, C sharp): the score read has the oboe line only |
| Painting | The Star (L'Étoile, also called Ballet), Edgar Degas (died 1917), about 1876 to 1878, Musée d'Orsay, Paris |
| File page | https://commons.wikimedia.org/wiki/File:Edgar_Degas_-_Ballet_(L%27%C3%89toile).jpg |
| Licence line | Public domain |
| Our file | `photos/swan-lake.jpg`, 385 x 560 px, quality 55 |
| Fit | `[0.036, -0.3, 0.928, 1.35]`: a crop. At its plain fit the dancer fills only half the picture; at 1.35 times she fills most of it, so her arm, head, skirt and leg can be drawn bold. The top of the scenery is cut off |
| Lines | the raised arm and her head, the skirt, her body and other arm, the leg she stands on, the man in black by the scenery, the frills of the skirt, the edge of the scenery, the line of the stage |

## blue-danube: The Blue Danube (Johann Strauss II, died 1899)

| | |
|---|---|
| Notes | waltz 1 of the Blue Danube (Op. 314), in D as Strauss wrote it: its first part (16 bars, the rising D F sharp A and the answering notes), its second part (17 bars), then the first part again, ending on its last note held |
| Checked against | the Mutopia Project's LilyPond source, `StraussJJ/O314/blue_danube/blue_danube.ly` (https://www.mutopiaproject.org/ftp/StraussJJ/O314/blue_danube/blue_danube.ly), the main theme after Christian Mondrup's four hand piano reduction, read on 2026-12-12. That copy is in C: every note here is a tone higher. Where the right hand plays two notes, the tune takes the top one (the answering notes). The first part played again at the end is our choice, to reach about a minute |
| Lengths | a quarter is 4 steps (`unit` 2, `len` 2), a bar of 3/4 is 12 steps; the tune starts with a rest so the bars and the chords line up |
| Chords | one root a bar (`chordLen` 12), from the left hand of the same source, a tone higher |
| Painting | The Kiss (Der Kuss), Gustav Klimt (died 1918), 1907 to 1908, Österreichische Galerie Belvedere, Vienna |
| File page | https://commons.wikimedia.org/wiki/File:The_Kiss_-_Gustav_Klimt_-_Google_Cultural_Institute.jpg |
| Licence line | Public domain |
| Our file | `photos/blue-danube.jpg`, 558 x 560 px, quality 40 (at 55 it was 89 956 bytes) |
| Fit | `[0.002, 0, 0.996, 1]`: the plain fit (the painting is square) |
| Lines | the left side of the tall gold shape of the two, its foot and right side, the two heads, the line between his robe and her dress, the edge of the meadow, the flowers of the meadow |

## spring: Spring (Vivaldi, died 1741)

| | |
|---|---|
| Notes | the opening ritornello of the first movement of Spring (La primavera, Op. 8 No. 1, RV 269), Allegro, first violin, bars 1 to 13 with its upbeat, in E major, an octave lower than written |
| Checked against | the Mutopia Project's LilyPond source of the first violin, `VivaldiA/O8/spring/spring-lys/spring1a.ly` (https://www.mutopiaproject.org/ftp/VivaldiA/O8/spring/spring-lys/spring1a.ly), read on 2026-12-12. Every note and length as there, an octave down; the trills are left out (the app plays each note once) and the tune ends on the E of bar 13 |
| Lengths | a sixteenth is 2 steps, an eighth 4 (`unit` 2, `len` 2), so a bar of 4/4 is two bars of the game; a rest before the upbeat lines the bars up with the chords |
| Chords | one root each half bar (`chordLen` 16), from the cello part of the same edition (`spring1d.ly`): E, with B where the cello goes to B |
| Painting | The Birth of Venus (La nascita di Venere), Sandro Botticelli (died 1510), about 1485, Uffizi Gallery, Florence |
| File page | https://commons.wikimedia.org/wiki/File:Sandro_Botticelli_-_La_nascita_di_Venere_-_Google_Art_Project_-_edited.jpg |
| Licence line | Public domain |
| Our file | `photos/spring.jpg`, 560 x 351 px, quality 55 |
| Fit | `[-0.298, 0, 1.595, 1]`: a crop. The painting is wide: at its plain fit Venus would be a small figure in a band across the middle. Here the height fills the picture and the middle lies under it: Venus, the shell, the cloak held out to her; the wind gods and the woman with the cloak are cut at the sides |
| Lines | her head, her long hair, her body, her arm across her breast, her other arm with the hand at her hair, the rim of the shell, its foot, the cloak held out to her |

## night-music: Eine kleine Nachtmusik (Mozart, died 1791)

| | |
|---|---|
| Notes | the first movement (Allegro) of the Serenade in G, K. 525, first violin, bars 1 to 18: the first theme, the rocket theme, and the piano answer, ending on the G of bar 18 held |
| Checked against | the Mutopia Project's LilyPond source, `MozartWA/KV525/eine-kleine-nachtmusik-mvt1/.../violin1.ly` (https://www.mutopiaproject.org/ftp/MozartWA/KV525/eine-kleine-nachtmusik-mvt1/eine-kleine-nachtmusik-mvt1-lys/violin1.ly), read on 2026-12-12; bars 1 to 4 also against the incipit on Wikipedia's page "Eine kleine Nachtmusik" (the same notes, the same octave). Written as there, with these changes: where the violin plays a chord the tune takes its top note; the trill before the F sharp in bars 6 and 8 is played as its main note G; the grace notes in bars 9, 10, 12 and 13 are left out; the last bar is the G alone, held |
| Lengths | an eighth is 4 steps (`unit` 2, `len` 2), a bar of 4/4 is two bars of the game |
| Chords | one root each half bar (`chordLen` 16), from the cello part of the same edition (`cello.ly`); where the cello plays the tune in unison (bars 1 to 4) or rests (bars 11 and 15), the root is our reading of the harmony: G, then D |
| Painting | Café Terrace at Night (Terrasse du café le soir), Vincent van Gogh (died 1890), 1888, Kröller-Müller Museum, Otterlo |
| File page | https://commons.wikimedia.org/wiki/File:Vincent_Willem_van_Gogh_-_Cafe_Terrace_at_Night_(Yorck).jpg (asked as `File:Vincent Willem van Gogh 015.jpg`, which leads there) |
| Licence line | Public domain |
| Our file | `photos/night-music.jpg`, 446 x 560 px, quality 45 (at 55 it was 72 516 bytes) |
| Fit | `[0.1018, 0, 0.7964, 1]`: the plain fit |
| Lines | three stars, the awning with its corner, the street going away into the night, the edge of the terrace, a table, the tree |

## clair-de-lune: Clair de Lune (Debussy, died 1918)

| | |
|---|---|
| Notes | Clair de Lune, the third piece of the Suite bergamasque (L. 75), the top voice of bars 1 to 16, in D flat major as written. The file spells the flats as sharps (D flat is C#, E flat is D#, G flat is F#, A flat is G#, B flat is A#), because the pack takes only sharps; they are the same keys |
| Checked against | the Mutopia Project's LilyPond source of the piano piece (after the E. Fromont edition of 1905), `DebussyC/L75/debussy_Ste_Bergamesq_Clair/debussy_Ste_Bergamesq_Clair.ly` (https://www.mutopiaproject.org/ftp/DebussyC/L75/debussy_Ste_Bergamesq_Clair/debussy_Ste_Bergamesq_Clair.ly), read on 2026-12-12. The top note of each chord or third, tied notes joined into one. In bars 1 and 9 the right hand first crosses down to a low third (on the lower staff); the tune leaves that out and rests there |
| Lengths | an eighth is 4 steps (`unit` 2, `len` 2), a bar of 9/8 is 36 steps; the duplets (two notes in the time of three eighths) are 6 steps each |
| Chords | three roots a bar, one each dotted quarter (`chordLen` 12): the bass note of the same edition, D flat, G flat, E flat, then the falling bass of bars 5 to 8 (D flat, C, B flat, A, A flat, G flat, F, A flat), and so on |
| Painting | Water Lilies (Nymphéas), Claude Monet (died 1926), 1906, Art Institute of Chicago (Mr. and Mrs. Martin A. Ryerson Collection) |
| File page | https://commons.wikimedia.org/wiki/File:Claude_Monet_-_Water_Lilies_-_1906,_Ryerson.jpg |
| Licence line | Public domain |
| Our file | `photos/clair-de-lune.jpg`, 560 x 538 px, quality 45 (at 55 it was over 60 000 bytes) |
| Fit | `[0, 0.0196, 1, 0.9607]`: the plain fit |
| Lines | a pink water lily, the pad under it, the bank of pads on the left, the willow's reflection rising through the water, the three islands of pads across the pond, the pads and flowers on the right going down to the last one |

## can-can: Can-Can (Offenbach, died 1880)

| | |
|---|---|
| Notes | the can-can tune of the Galop infernal from Orphée aux enfers (1858), in G major: its first half (ending on the high run down) and its second half, played twice, with the first and second endings of the source; the last G held |
| Checked against | the lead sheet in ABC "The Can Can (The Galop from Orpheus in the Underworld)", marked Public Domain, in the public GitHub repository `oriolcolomefont/The-Sound-of-AI-workshop`, file `wikifonia-dataset/original-abc/JacquesOffenbachTheCanCanTheGalopfromOrpheusintheUnderworld.abc` (a Wikifonia transcription), read on 2026-12-12: its section "Leg in F", 16 bars with two endings, written in G (the same written key and octave as ours). Compared bar by bar, all 33 bars. Our earlier notes (from memory) differed in three places, now changed to the source: the first note of each half is one G held two beats, not two Gs; the first ending is G then low D, not G and a rest; the second ending is G, G, G (a dotted figure) before the last G. The other notes agreed. The note count stayed 98 |
| Chords | one root a bar (`chordLen` 16), from the chord names of the same lead sheet (G and D7) |
| Lengths | an eighth is 4 steps (`unit` 2, `len` 2), a bar of 2/4 is one bar of the game (16 steps) |
| Painting | At the Moulin Rouge (Au Moulin Rouge), Henri de Toulouse-Lautrec (died 1901), 1892 to 1895, Art Institute of Chicago |
| File page | https://commons.wikimedia.org/wiki/File:Henri_de_Toulouse-Lautrec_-_At_the_Moulin_Rouge_-_Google_Art_Project.jpg |
| Licence line | Public domain |
| Our file | `photos/can-can.jpg`, 560 x 491 px, quality 55 |
| Fit | `[0, 0.0616, 1, 0.8768]`: the plain fit |
| Lines | the pale green face at the right edge and her hair, the woman in black standing at the back, the man in the top hat, the red hair of the woman seen from behind, the man in the bowler hat, the table, the bentwood chair, the rail across the front |

## william-tell: William Tell (Rossini, died 1868)

| | |
|---|---|
| Notes | the galop theme of the finale of the overture to Guillaume Tell (1829), in F major as the source writes it: the upbeat and 8 bars, then the same again an octave higher, as the source asks ("Repeat one octave higher"); the last F held |
| Checked against | the LilyPond piano sheet "William Tell Overture, Fragment" in the public GitHub repository `arbitrary-dev/piano-sheets`, file `src/rossini-william-tell.ly`, read on 2026-12-12: every note and length of its melody staff, nothing left out (it already writes the theme in plain eighths and quarters, with no repeated sixteenths). Second witness: the tune "William Tell Overture" (Rossini, arranged by Hugh Barwell) in the Nottingham Music Database, public GitHub repository `jukedeck/nottingham-dataset`, file `ABC_cleaned/reelsu-z.abc`, in C: the same tune, the same shape of phrase and harmony; it differs in two bars of rhythm (its bar 1 ends on two quarters, and its bar 3 has no third repeated note), and there we follow the first source, whose bars give the well-known "da-da-dum" three times before the three rising notes |
| Lengths | an eighth is 4 steps (`unit` 2, `len` 2), a bar of 4/4 is two bars of the game (32 steps); an 8-step rest before the upbeat lines the bars up with the chords |
| Chords | two roots a 4/4 bar (`chordLen` 16), from the bass staff of the first source: F, with C in bars 4 and 7 |
| Painting | Napoleon Crossing the Alps (Bonaparte franchissant le Grand-Saint-Bernard), Jacques-Louis David (died 1825), 1801, Château de Malmaison, Rueil-Malmaison |
| File page | https://commons.wikimedia.org/wiki/File:David_-_Napoleon_crossing_the_Alps_-_Malmaison1.jpg |
| Licence line | Public domain |
| Our file | `photos/william-tell.jpg`, 477 x 560 px, quality 45 (52 337 bytes) |
| Fit | `[0.0741, 0, 0.8518, 1]`: the plain fit |
| Lines | the bicorne hat and the raised arm, the cloak flying on the left, the horse's head, the cloak on the right, the rider's leg and boot, the horse's chest and raised forelegs, its back, rump and tail, the rock with the carved names |
