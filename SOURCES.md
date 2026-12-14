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

## morning-mood: Morning Mood (Grieg, died 1907)

| | |
|---|---|
| Notes | Morning Mood (Morgenstemning), the first piece of the Peer Gynt Suite No. 1, Op. 46, bars 1 to 16, in E major: the theme high (bars 1 to 4), the same an octave lower going to G sharp (5 to 8), the theme in G sharp high (9 to 12) and an octave lower going to B major (13 to 16); the last B held |
| Checked against | Grieg's own piano arrangement, Schirmer's Library vol. 205 (G. Schirmer, edited by Louis Oesterle), the scan on Wikimedia Commons `File:First Peer Gynt suite. Op. 46 (IA 31761045200615).pdf` (https://commons.wikimedia.org/wiki/File:First_Peer_Gynt_suite._Op._46_(IA_31761045200615).pdf, licence line Public domain), its page 7 read note by note on 2026-12-13 (page images of 1280 and 3840 px from Commons). The top voice of the right hand, every note and length as there; the grace notes are left out. Bars 1 to 4 also against the incipit on page 287 of `File:Orchesterwerke Romantik Themen.pdf` (Public domain): the same notes, the same octave. B sharp is written as C (the same key), because the pack takes only sharps. Read with care in the large page image: the fifth note of bar 11 is B sharp and the fifth note of bar 15 is C sharp, as the score has them |
| Lengths | an eighth is 4 steps (`unit` 2, `len` 2), a sixteenth 2, a bar of 6/8 is 24 steps. In bar 16 the B is a quarter in the score; here it is held 48 steps, so the tune ends after the cadence in B major |
| Chords | one root each dotted quarter (`chordLen` 12), our reading of the harmony with the left hand of the same page: E in bars 1 to 7, G sharp in bars 8 to 15, C sharp under the second half of bars 3, 7, 11 and 15, B in bar 16 and the held B |
| Painting | Impression, Sunrise (Impression, soleil levant), Claude Monet (died 1926), 1872, Musée Marmottan Monet, Paris |
| File page | https://commons.wikimedia.org/wiki/File:Monet_-_Impression,_Sunrise.jpg |
| Licence line | Public domain |
| Our file | `photos/morning-mood.jpg`, 560 x 434 px, quality 55 (36 093 bytes), from the 960 px copy fetched on 2026-12-13 |
| Fit | `[-0.145, 0, 1.29, 1]`: a crop. The painting is wide; here its height fills the picture and its middle lies under it, so the sun, its reflection and the two boats are big. The left and right edges of the harbour are cut off |
| Lines | the sun, round once, then down its red reflection; the rowing boat with the man standing in it, his oar and the dark reflection under it; the second boat and the masts and cranes of the harbour behind it; the far shore with the masts on the right |

## minuet-in-g: Minuet in G (Christian Petzold, died 1733; long printed as Bach's)

| | |
|---|---|
| Notes | the Minuet in G, BWV Anh. 114, from the Notebook for Anna Magdalena Bach (1725), now given to Christian Petzold: its first part (bars 1 to 16, without the repeat) and the first half of its second part (bars 17 to 24, ending on the D of the cadence in D major), the right hand |
| Checked against | the Mutopia Project's LilyPond source, `BachJS/BWVAnh114/anna-magdalena-04/anna-magdalena-04.ly` (https://www.mutopiaproject.org/ftp/BachJS/BWVAnh114/anna-magdalena-04/anna-magdalena-04.ly), after the Bach-Gesellschaft edition, placed in the public domain by its typesetter, read on 2026-12-13, and the MIDI file LilyPond made from it (`anna-magdalena-04.mid`), read note by note with a small reader of our own. Every note and length of the upper voice as there; the mordents, the trill and the grace note before bar 8 are left out (the app plays each note once) |
| Lengths | a quarter is 8 steps (`unit` 2, `len` 4), an eighth 4, a bar of 3/4 is 24 steps |
| Chords | one root a bar (`chordLen` 24), our reading of the harmony with the bass of the same source: G, G, C, G, A, G, D, D, G, G, C, G, A, G, D, G, then G, D, E, A, A, G, D, D |
| Why not the Canon | the brief suggested Pachelbel's Canon in D for this painting. The free sources found (the LilyPond on Wikipedia's page and a public domain image on Commons) give only the first ten bars of the first violin, 47 notes, under the pack's 70; Mutopia's copy is an arrangement that moves the line by octaves. The Canon waits for a fuller free score (`docs/plan/8-more-tunes.md`) |
| Painting | Girl with a Pearl Earring (Meisje met de parel), Johannes Vermeer (died 1675), about 1665, Mauritshuis, The Hague |
| File page | https://commons.wikimedia.org/wiki/File:1665_Girl_with_a_Pearl_Earring.jpg |
| Licence line | Public domain |
| Our file | `photos/minuet-in-g.jpg`, 473 x 560 px, quality 50 (36 437 bytes; at 55 it was 45 044), from the 960 px copy fetched on 2026-12-13 |
| Fit | `[-0.19, -0.126, 1.1, 1.3023]`: a crop. At its plain fit her head fills only the upper right; at 1.3 times it fills most of the picture, so the turban, the face and the pearl can be drawn bold. The dark background on the left and the lower edge are cut off |
| Lines | the top of the blue turban to the knot of the yellow cloth; the cloth hanging down her back, round its blue end and up to her ear; the lower edge of the turban back across her head and down her face; her chin, jaw, neck and the white collar; her back, the collar across and her shoulder; her lips; and last the pearl, on the long D |

## rondo-alla-turca: Rondo alla Turca (Mozart, died 1791)

| | |
|---|---|
| Notes | the third movement of the Piano Sonata in A, K. 331: the upbeat and its first section in A minor, bars 1 to 8, the part in C major, bars 9 to 16, and the theme again with its ending, bars 17 to 24, without the repeats, the right hand's top line |
| Checked against | the Mutopia Project's `MozartWA/KV331/KV331_3_RondoAllaTurca` (https://www.mutopiaproject.org/ftp/MozartWA/KV331/KV331_3_RondoAllaTurca/), LilyPond files `KV331_3_RondoAllaTurca.ly` and `KV331_3_RondoAllaTurcaNotes.ly` (source IMSLP, placed in the public domain by the typesetters Rune Zedeler and Chris Sawer, Mutopia-2015/08/13-108), read on 2026-12-13, and the MIDI file LilyPond made from them, read note by note with a small reader of our own. Every note and length as there, with three changes the app needs: the grace notes G and A before the B of bars 5 to 7 are left out; the trill on the B of bar 23 (a dotted eighth and two 32nds) is one B a quarter long; the last C6 of bar 20, written `c'4*1/2 s8`, is played as the quarter it is written as. In the chords of bars 5 to 7 the top note is the one we play |
| Lengths | a sixteenth is 4 steps (`unit` 4, `len` 1), an eighth 8, a quarter 16, a bar of 2/4 is 32 steps. The tune starts with a rest of a quarter, so the upbeat falls on the second half of the first bar and the bars line up with the chords |
| Chords | one root a bar (`chordLen` 32), our reading of the harmony with the left hand of the same source: A for the upbeat, then A, A, A, A, E, E, E, E, C, G, C, G, A, E, A, E, A, A, A, F (the left hand's F, A and D sharp), E, A, E, A |
| Painting | Sunflowers (fourth version, the one in London), Vincent van Gogh (died 1890), August 1888, National Gallery, London |
| File page | https://commons.wikimedia.org/wiki/File:Vincent_van_Gogh_-_Sunflowers_(1888,_National_Gallery_London).jpg |
| Licence line | Public domain |
| Our file | `photos/rondo-alla-turca.jpg`, 440 x 560 px, quality 45 (36 996 bytes), from the 960 px copy fetched on 2026-12-13 |
| Fit | `[0.1071, 0, 0.7857, 1]`: the whole painting, as tall as the picture |
| Lines | twelve short lines, one for each phrase: the stem of the top flower down into the bunch and up to the flower beside it, that flower and the top one; in the C major part four flowers round the bunch, left, middle, right and top right; then, with the theme again, the stem from the top right flower, a drooping stem, the big flower low in the middle, and last the vase, round from its right edge to its left, ending on the long A |

## the-entertainer: The Entertainer (Scott Joplin, died 1917)

| | |
|---|---|
| Notes | The Entertainer, a ragtime two step (1902): the introduction, bars 1 to 4, and the first strain, bars 5 to 20, played once (its first ending), the top line |
| Checked against | the Mutopia Project's `JoplinS/entertainer` (https://www.mutopiaproject.org/ftp/JoplinS/entertainer/), LilyPond file `entertainer.ly`, "Reproduction of original edition (1902)", placed in the public domain by the typesetter Chris Sawer (Mutopia-2016/11/25-263), read on 2026-12-13, and the MIDI file LilyPond made from it, read note by note with a small reader of our own. Every note and length as there, with two changes: in the chords and octaves of the right hand we play the top note, and the last C is held to the end of bar 20 instead of the two sixteenths (D, D sharp) that lead back into the repeat. Bar 3's A, B, A, A flat (written on the lower staff, but the same line) are in, the A flat written as G sharp |
| Lengths | a sixteenth is 4 steps (`unit` 4, `len` 1), an eighth 8, a bar of 2/4 is 32 steps; the tied notes are one note each (the C of bar 5 into bar 6 is 6 sixteenths long) |
| Chords | one root a bar (`chordLen` 32), our reading of the harmony with the left hand of the same source: G for the four bars of the introduction, then C, F, G, C, C, F, D, G, C, F, G, C, C, F, G, C |
| Painting | A Sunday on La Grande Jatte (Un dimanche après-midi à l'Île de la Grande Jatte), Georges Seurat (died 1891), 1884 to 1886, Art Institute of Chicago |
| File page | https://commons.wikimedia.org/wiki/File:A_Sunday_on_La_Grande_Jatte,_Georges_Seurat,_1884.jpg |
| Licence line | Public domain |
| Our file | `photos/the-entertainer.jpg`, 560 x 372 px, quality 45 (44 310 bytes; the painted dots make the file large, so the quality is lower than the others), from the 960 px copy fetched on 2026-12-13 |
| Fit | `[-0.5054, 0, 1.5054, 1]`: a crop. The painting is half again as wide as it is tall; the picture shows its right two thirds, from the tree and the lady with the orange parasol to the lady with the bustle on the right. The water and the people on the left bank are cut off |
| Lines | the introduction falls down the big tree, from a branch at the top to the foot of its trunk; the orange parasol and the lady under it; the black dog, its back and head, then its legs; and the lady on the right: her hat, face and front, her skirt and its hem, then up her back over the bustle to her head, ending with her dark parasol on the long C |

## toreador: Toreador Song (Bizet, died 1875)

| | |
|---|---|
| Notes | the refrain of the Toreador Song from Carmen (1875), as the opera's Prelude plays it: first quietly in the middle register (its 20 bars), then, after two linking bars we leave out, loud an octave higher (its first 12 bars, to the end of the phrase on the long A). The top line |
| Why not the Habanera | the brief suggested the Habanera. The free sources found were the four bars on Wikipedia and scanned vocal and piano scores on Commons; the Toreador refrain is just as famous and has a typeset free score, so it took the Habanera's place. The Habanera stays on the list in `docs/plan/8-more-tunes.md` |
| Checked against | the Mutopia Project's `BizetG/prelude` (https://www.mutopiaproject.org/ftp/BizetG/prelude/), LilyPond file `prelude.ly`, "Carmen - Prelude" after the Schirmer edition of 1895, typeset by Alex O'S (Mutopia-2005/11/22-635, Creative Commons Attribution-ShareAlike 2.5), read on 2026-12-13, and the MIDI file LilyPond made from it, read note by note with a small reader of our own. Every note and length as there, with these changes: the acciaccaturas (the B flat before the A) and the triplet turns (D E D, A B flat A) are left out, each turn played as its main note, an eighth; in the loud part the short rests after the staccato chords are folded into the notes (C, rest, D, rest, C is played C quarter, D dotted eighth, C sixteenth, the rhythm of the quiet part); B flat is written as A sharp |
| Lengths | a sixteenth is 2 steps (`unit` 2, `len` 2: a plain note is an eighth, 4 steps), a quarter 8, a bar of 2/4 is 16 steps; the long E of bars 15 to 17 is 18 sixteenths (`E5:18`) |
| Chords | one root a bar (`chordLen` 16), our reading of the harmony with the left hand of the same source: F, F, F, F, G (G minor), F, D, C, A# (B flat), G, D, D, A, E, A, A, A#, A#, C, F, then for the loud part F, F, F, F, G, F, D, C, A#, G, D, D |
| Painting | Bal du moulin de la Galette, Pierre-Auguste Renoir (died 1919), 1876, Musée d'Orsay, Paris |
| File page | https://commons.wikimedia.org/wiki/File:Pierre-Auguste_Renoir,_Le_Moulin_de_la_Galette.jpg |
| Licence line | Public domain |
| Our file | `photos/toreador.jpg`, 560 x 417 px, quality 38 (43 986 bytes; at 45 it was 55 340), from the 960 px copy fetched on 2026-12-13 |
| Fit | `[-0.1715, 0, 1.3429, 1]`: the middle of the painting, as tall as the picture; a little of its left and right edges is cut off |
| Lines | the quiet refrain draws the people: the dancer on the left, from her red hair down her back to her hem; the young woman leaning in the middle, her head and her dark jacket; the girl sitting in front of her, her head (on the long E) and her striped dress. The loud refrain draws the furniture: the green bench, the back of the yellow chair, and its rungs, ending on the long A |

## traumerei: Träumerei (Robert Schumann, died 1856)

| | |
|---|---|
| Notes | Träumerei, No. 7 of Kinderszenen, Op. 15 (1838): the upbeat and bars 1 to 8 (its first phrase, without the repeat), then bars 17 to 24 (its last phrase, with the ending). The middle phrase, bars 9 to 16, is left out: the whole piece has 122 melody notes and a pack tune may have at most 120. The top line |
| Why not the Ride of the Valkyries | the brief suggested the Ride of the Valkyries for this painting. No typeset free score of it was found (Mutopia has no Wagner); the free vocal score on Commons (Klindworth, `File:Der Ring des Nibelungen. The Nibelung's ring. The Valkyrie - vocal score by Karl Klindworth (IA derringdesnibeluwagn).pdf`, the Ride from PDF page 192, score page 184) is a dense piano reduction we could not check note by note in this batch. Träumerei, a quiet dream, took its place; the Ride stays on the list in `docs/plan/8-more-tunes.md` |
| Checked against | the Mutopia Project's `SchumannR/O15/SchumannOp15No07` (https://www.mutopiaproject.org/ftp/SchumannR/O15/SchumannOp15No07/), LilyPond file `SchumannOp15No07.ly` (source "Leichte Stücke, 1900", typeset by Ying-Chun Liu, public domain, Mutopia-2005/12/27-504), read on 2026-12-13, and the MIDI file LilyPond made from it, read note by note with a small reader of our own. Every note and length of the melody voice as there; the grace note C before the C of bar 8 is left out, and where the melody is a chord (bars 3, 4, 23, 24) we play its top note. B flat is written as A sharp, E flat as D sharp |
| Lengths | an eighth is 4 steps (`unit` 2, `len` 2), a quarter 8, a bar of 4/4 is 32 steps; the long F that opens each phrase is five eighths (`F4:10`). The tune starts with a rest of a quarter, so the upbeat fills the first half bar and the chords line up |
| Chords | one root every half bar (`chordLen` 16), our reading of the harmony with the left hand of the same source: C for the rest and the upbeat, then F, F, F, A# (B flat), C, F, F, C, F, F, F, A, D, G, G, C, and for the last phrase F, F, F, A#, C, F, F, C, F, F, F, G, C, G, G, F |
| Painting | Wanderer above the Sea of Fog (Der Wanderer über dem Nebelmeer), Caspar David Friedrich (died 1840), about 1817, Hamburger Kunsthalle |
| File page | https://commons.wikimedia.org/wiki/File:Caspar_David_Friedrich_-_Wanderer_above_the_sea_of_fog.jpg |
| Licence line | Public domain |
| Our file | `photos/traumerei.jpg`, 437 x 560 px, quality 60 (34 084 bytes), from the 960 px copy fetched on 2026-12-13 |
| Fit | `[-0.0612, -0.26, 1.1224, 1.4383]`: a crop. The painting is taller than wide; at 1.12 times the picture's width its sky above the far mountain and the foot of the rock below are cut off, so the wanderer and the fog fill the picture |
| Lines | the first phrase draws the far mountain on the left; the wanderer, his head, his right shoulder, the arm on his hip and his stick; his left side down to his foot; and the rock he stands on. The last phrase draws the rocks in the fog on the right, the far ridge on the right with its rock tower, the far ridge on the left, and the rocks in the fog on the left, ending on the long F |

## moonlight: Moonlight Sonata (Beethoven, died 1827)

| | |
|---|---|
| Notes | the first movement (Adagio sostenuto) of the Piano Sonata No. 14 in C sharp minor, Op. 27 No. 2: the melody that sings over the triplets, from its entry with the upbeat in bar 5 to the cadence in F sharp minor on the first beat of bar 23, then the return of the theme from its upbeat in bar 42 to the C sharp on the first beat of bar 60. Bars 23 (after its first beat) to 41 are left out (the theme in F sharp minor and the development, where the line goes into the triplets): bar 23 and bar 42 have the same shape, so the F sharp of bar 23 leads straight into the upbeat of bar 42. The top line |
| Checked against | the Mutopia Project's `BeethovenLv/O27/moonlight` (https://www.mutopiaproject.org/ftp/BeethovenLv/O27/moonlight/), LilyPond file `moonlight1-a4.ly` in `moonlight-lys.zip` ("Sonata No. 14, 'Moonlight'", first movement, source "Berners, 1908 (edited by A. Winterberger)", typeset by Stewart Holmes, Creative Commons Attribution-ShareAlike 2.5, Mutopia-2007/02/11-276), read on 2026-12-13, and the MIDI file LilyPond made from it (`moonlight1.mid` in `moonlight-mids.zip`), read note by note with `tools/midi-notes.js`. Every note and length of the melody voice (`topmain`) as there, with these changes: the F sharp of bar 23, written on the lower staff, is in (it is the same voice); the last C sharp, a quarter in bar 60, is held to the end of its bar (16 steps), so the tune ends on it; the triplets and the bass are left out (the game's bass plays the chord roots). The dotted rhythm is played as the score writes it, a dotted eighth and a sixteenth: the score's triplets are only in the accompaniment, so the melody sits on the step grid exactly as written (players often place the sixteenth with the last triplet eighth; the score writes a sixteenth, and so do we). B sharp is written as C (bars 48, 50, 52, 54), the same key, because the pack takes only sharps |
| Lengths | a sixteenth is 1 step (`unit` 1, `len` 4: a plain note is a quarter, 4 steps), a half 8, a dotted half 12, a bar of 2/2 is 16 steps. The tune starts with a rest of a quarter and the upbeat (half a bar), so the bars line up with the chords. Four lines end on a quarter followed by a rest of 8 to 24 steps (E of bar 9, B of bar 15, F sharp of bar 23, E of bar 46), which leaves time to lift |
| Chords | one root each half bar (`chordLen` 8), our reading of the harmony from the left hand and the triplets of the same source; a six-four chord is read as its bass note (bars 8, 14, 22, 59): C# for the upbeat, then G# G#, C# F#, B B, E E, E E, G G, C F#, B E, F# F#, B B, E E, B B, E E, B G#, C# F#, G C, C# C#, F# (bar 23) and C# (the upbeat of bar 42), then G# G#, C# F#, B B, E E, B B, E G#, G# C#, D G#, C# C#, F# F#, C# C#, F# F#, C# F#, B B, A G#, F# F#, G# G#, C# C# (bar 60 and the held C sharp) |
| Painting | Nocturne: Blue and Gold, Old Battersea Bridge, James McNeill Whistler (died 1903), about 1872 to 1875, Tate Britain, London |
| File page | https://commons.wikimedia.org/wiki/File:James_Abbot_McNeill_Whistler_006.jpg |
| Licence line | Public domain (the page's templates: PD-old-100, PD-Art from The Yorck Project). The file's own embedded description names a photograph by Tate; under Commons' PD-Art rule a faithful photograph of a two dimensional public domain painting adds no new right, and our copy carries no metadata |
| Our file | `photos/moonlight.jpg`, 424 x 560 px, quality 90 (42 673 bytes), made with Pillow 13 (Lanczos resize, no metadata kept; there is no `sips` in the cloud), from the 960 px copy fetched on 2026-12-13 |
| Fit | `[0.08, -0.08, 0.84, 1.1094]`: a crop. The painting is taller than wide; at 0.84 of the picture's width a little of the sky above the bridge and of the water under the barge is cut off, so the bridge, the pier and the barge fill the picture, with a dark band at the left and right |
| Lines | the first part draws the bridge: the deck across the top, left to right; the great pier, down its left side and up its right; and the gold of the fireworks falling past the deck. The return draws the river: the far shore on the right, the barge from its stern to its raised bow, the man standing on it bent forward (drawn about twice his painted size, so a fingertip can draw him; his head is bare), and the Chelsea shore on the left with the church tower (drawn taller than painted), ending on the long C sharp at the left edge |

## nocturne: Nocturne in E flat (Chopin, died 1849)

| | |
|---|---|
| Notes | the Nocturne in E flat, Op. 9 No. 2 (published 1833): the upbeat and bars 1 to 8, the theme (bars 1 to 4) and the same theme with Chopin's own ornaments (bars 5 to 8), ending on the E flat of bar 8. The top line |
| Checked against | the Mutopia Project's `ChopinFF/O9/chopin_nocturne_op9_n2` (https://www.mutopiaproject.org/ftp/ChopinFF/O9/chopin_nocturne_op9_n2/), LilyPond file `chopin_nocturne_op9_n2.ly` (source G. Schirmer, New York, 1881, made from the scans at the Library of Congress, typeset by Renato Biolcati Rinaldi, Creative Commons Attribution-ShareAlike 3.0, Mutopia-2014/12/18-1590), read on 2026-12-13, and the MIDI file LilyPond made from it (`chopin_nocturne_op9_n2.mid`), read note by note with `tools/midi-notes.js` (its bars count from the upbeat, so they run an eighth ahead of the score's). Every note and length of the top line as there, with these changes: the turn sign over the C of bar 2, the mordents in bar 5, the trill on the F of bar 7 with its two closing grace notes (E, F) and the acciaccatura A flat before the C of bar 8 are left out (the app plays each written note once); the E flat of bar 8 (a dotted quarter tied to an eighth) is held through the two eighths D, E flat that lead into bar 9, and 36 steps more, so the tune ends on it. Flats are written as sharps (B flat as A#, E flat as D#, A flat as G#, D flat as C#) |
| Lengths | a sixteenth is 2 steps (`unit` 2, `len` 1: a plain note is a sixteenth), an eighth 4, a dotted quarter 12, a bar of 12/8 is 48 steps; the E flat of bar 5 (a quarter tied to a sixteenth) is `D#5:5`, the last E flat 60 steps (`D#5:30`). The tune starts with a rest of 8 steps and the upbeat B flat, so the beats line up with the chords |
| Chords | one root each dotted quarter (`chordLen` 12), our reading of the left hand of the same source (a bass note and two chords each beat): E flat for the upbeat, then for bars 1 to 4, and again for 5 to 8, D# D# D# D# (E flat; beat 2 over the E flat in the bass, beat 4 over D), C C F F (C seventh, F minor), A# G C A (B flat seventh, G seventh over B, C minor, the diminished seventh on A), A# A# D# D#; then D# three times under the held E flat |
| Painting | The Lady of Shalott, John William Waterhouse (died 1917), 1888, Tate Britain, London |
| File page | https://commons.wikimedia.org/wiki/File:John_William_Waterhouse_-_The_Lady_of_Shalott_-_Google_Art_Project.jpg |
| Licence line | Public domain |
| Our file | `photos/nocturne.jpg`, 560 x 430 px, quality 69 (44 736 bytes), made with Pillow 13 (Lanczos resize, no metadata kept; there is no `sips` in the cloud), from the 960 px copy fetched on 2026-12-13 |
| Fit | `[-0.325, -0.075, 1.4, 1.075]`: a crop. The painting is wide; at 1.4 times the picture's width the reeds on the left, the trees above and the water below are cut off, and the picture reaches from her hand on the chain to the carved prow |
| Lines | the theme draws the Lady: her head (her hair as hair, the thin circlet left out); her long hair, falling on the right and then on the left; her arm reaching down to the chain. The theme with its ornaments draws the boat: her lap and the white dress across to her feet; the edge of the boat on to the high prow, up to its carving and down the bow; the bottom of the hull; and last the cloth that hangs over the side, ending on the long E flat |

## spring-song: Spring Song (Mendelssohn, died 1847)

| | |
|---|---|
| Notes | Songs without Words, Op. 62 No. 6 in A, "Spring Song" (composed 1842; No. 30 of the collection, "Allegretto grazioso"): bars 1 to 19 (the theme, which closes on E in bar 8; its answer, which closes in A in bar 15; and the two falling runs E, D sharp, D, C sharp, B, G sharp, F sharp, E of bars 16 to 19), then the quiet return of the theme (its first 8 bars, note for note the same as bars 1 to 8), then the four bars of the coda that rise into the last A. The top line |
| Checked against | the scan on Wikimedia Commons of the Songs without Words for piano solo (C. F. Peters, Leipzig, about 1890, in Mendelssohn's collected works, fingering by Kullak, from the National Library of Belarus), https://commons.wikimedia.org/wiki/File:Lieder_ohne_Worte_-_fur_pianoforte_solo(1890)_--_BY-NLB-br0000169481_--_6286944.pdf (licence line: Public domain), its pages 69 to 71 (the book's pages 65 to 67), read note by note from the page images on 2026-12-14. Every note and length of the top line as there, with these changes: the grace notes of bars 17 and 19 and the little runs of the coda are left out (the app plays each written note once); a note tied over to a sixteenth is one note; B sharp is written as C (bar 5, the same bar of the return, and the coda's second bar); bars 20 to the return (the second part of the piece) and the second phrase of the return are left out, so the coda follows the return's eighth bar (its first bar starts like bar 1); the run and the chords of the last bar are left out, and the A that opens the last line is held two bars. No octave moves |
| Lengths | a sixteenth is 2 steps (`unit` 2, `len` 2: a plain note is an eighth), a bar of 2/4 is 16 steps; a quarter tied to a sixteenth is `:5`, a dotted quarter `:6`, a quarter `:4`; the last A 32 steps (`A4:16`). 110 notes, 528 steps (33 bars). In the seven musics: Psytrance 55 s, Hi-Tech 83 s (at half speed), Hip hop 88 s, Trance 57 s, Techno 61 s, Jazz 68 s, Rock 64 s; the usual gap between two lights 0.41 to 0.67 s |
| Chords | one root each bar (`chordLen` 16), our reading of the left hand of the same pages (the game's bass plays roots, so a chord over another bass note keeps its root): bars 1 to 8 A A B B E A B E (bar 2 over C sharp, bar 3 B minor over D, bar 5 over G sharp, bar 7 B seventh over F sharp), bars 9 to 15 A A B F# B E A (bar 12 F sharp over A sharp), bars 16 to 19 A E A E (A over C sharp, E seventh over D), the return as bars 1 to 8, the coda and the held A over an A in the bass: A six times |
| Painting | Plum Park in Kameido (Commons: "Plum Garden, Kameido"), from One Hundred Famous Views of Edo, Utagawa Hiroshige (died 1858), 1857, colour woodblock print; this print at the Iris & B. Gerald Cantor Center for Visual Arts, Stanford University (Google Art Project) |
| File page | https://commons.wikimedia.org/wiki/File:Ando_Hiroshige_-_Plum_Garden,_Kameido_-_Google_Art_Project.jpg |
| Licence line | Public domain |
| Our file | `photos/spring-song.jpg`, 373 x 560 px, quality 69 (44 473 bytes), made with Pillow 13 (Lanczos resize, no metadata kept; there is no `sips` in the cloud), from the 960 px copy fetched on 2026-12-14, cropped to the print (the paper around it cut off: 31, 25 to 933, 1380 of the 960 x 1406 copy) |
| Fit | `[0.12, -0.09, 0.76, 1.141]`: the print is tall; at 0.76 of the picture's width it stands in the middle, and the sky above the highest blossoms and the meadow at its foot reach a little past the picture |
| Lines | the theme draws the great limb: its upper edge from the red signature on the left up to the right edge, then its lower edge back and down into the loop of the trunk. Its answer draws the trunk that rises from the limb to the top of the print, the branch that leaves it to the left and runs out to the blossoms at the top left, a plum blossom there drawn large around the painted one, and the branch to the right. The return draws the thin tree on the left, from the top down to the fence, and the bottom of the trunk's loop around the green, up to the right. The coda draws the thin tree on the right, then the big white blossom in the loop, drawn large, and a stroke up along the loop that ends on the long A |

## the-swan: The Swan (Saint-Saëns, died 1921)

| | |
|---|---|
| Notes | Le Cygne, No. 13 of Le Carnaval des animaux (1886), as published in 1887 for cello and piano: the whole cello line, bars 2 to 27. Every note and length as written, with these changes: played an octave up (the cello's E3 to D5 sounds as E4 to D6, MIDI 64 to 86); bar 1 (the piano's bar of introduction) is left out, so the tune starts on the cello's first G; tied notes are played as one note (the A of bars 3 and 19, the B of bar 5, the A sharp of bar 7, the D of bars 9 and 11, the C of bar 13, the G of bars 26 and 27); the last G (a dotted whole tied to a dotted half and an eighth) keeps its full 9 and a half quarters, and the rests after it and bar 28 (the piano's last eighth under a fermata) are left out. The F naturals of bars 12 and 17 are played as written. Dynamics, the accent of bar 24, rit., Lento and a tempo are not played (the app plays each note at its written length) |
| Checked against | the scan on Wikimedia Commons of "Le Cygne, extrait du Carnaval des animaux. Mélodie pour violoncelle et piano par C. Saint-Saëns" (Paris, Durand & Schoenewerk, 1887, plate D. S. 3767; Bibliothèque nationale de France, Gallica bpt6k319529z; licence on Commons: Public domain), read on 2026-12-14: the cello part, page 03 of 12 (https://commons.wikimedia.org/wiki/File:Le_Cygne,_extrait_du_Carnaval_des_animaux._M%C3%A9lodie_pour_violoncelle_et_piano_par_C._Saint-Sa%C3%ABns..._-_bpt6k319529z_(03_of_12).jpg), read note by note in the tenor clef (staff lines and heads measured on the 1920 px copy), and the cello line of the piano score, pages 07 to 09 of 12 (the same file name with "(07_of_12)", "(08_of_12)", "(09_of_12)"); page 05 is the title page with the publisher and the year. The Mutopia Project has no Le Cygne (only Saint-Saëns's Romance Op. 36 and Morceau de concert Op. 94) |
| Lengths | an eighth is 2 steps (`unit` 2, `len` 2: a plain note is a quarter, 4 steps), a half 8, a dotted half 12, a bar of 6/4 is 24 steps; the A of bar 3 (a half tied to an eighth) is `A4:5`, the B of bar 5 `B5:7`, the B of bar 21 (a dotted whole) `B5:12`, the last G `G5:19` (38 steps). 113 notes, 614 steps |
| Chords | one root each half bar (`chordLen` 12, a dotted half), our reading of the piano part of the same edition (pages 07 to 09: sixteenths in the right hand, eighths in the left). The roots, never the pedal G that the left hand keeps under bars 3 to 7 and 19 to 20. Bar by bar: 2 G G; 3 A A (A minor seventh over G); 4 A D (A minor seventh, then D seventh, both over G); 5 G G; 6 G G; 7 F# F# (the diminished seventh A sharp, C sharp, E, G over G, counted as F sharp seventh without its root, then F sharp seventh); 8 B F# (B minor over F sharp, F sharp seventh); 9 B B; 10 G A (G over B, then the diminished seventh C sharp, E, G, B flat over B flat, counted as A seventh); 11 D D (D seventh over A, then over D); 12 F G (F over A, then the diminished seventh B, D, F, A flat over A flat, counted as G seventh); 13 C C (C seventh with its fourth over G, then C seventh); 14 F A (F major seventh, A minor over E); 15 D A (D major, A minor over E); 16 F A (F major seventh, A major over E); 17 D D (D minor, then D seventh over a bass falling C, B, A); 18 G G; 19 A A; 20 A D (as bars 3 and 4); 21 G E (G seventh, its bass falling to F, then E seventh); 22 A D (A minor, D seventh over A); 23 G A (G over B, A minor seventh over E); 24 G G (G over D; the piano rests under the second half); 25 G D (E, G, B over a D bass, counted as G with an added sixth, then D seventh); then G four times under the held G (bars 26 and 27, G with an added sixth, high; the tune ends inside bar 27). 52 roots |
| Painting | Lake Geneva from Chexbres (Der Genfersee von Chexbres aus), Ferdinand Hodler (died 1918), 1905, Kunstmuseum Basel (oil on canvas, 82.1 x 104.2 cm, as the file's own data says) |
| File page | https://commons.wikimedia.org/wiki/File:Ferdinand_Hodler_-_Der_Genfersee_von_Chexbres_aus.jpg |
| Licence line | Public domain |
| Our file | `photos/the-swan.jpg`, 560 x 443 px, quality 72 (44 758 bytes), made with Pillow 13 (Lanczos resize, no metadata kept; there is no `sips` in the cloud), from the 960 px copy fetched on 2026-12-14 |
| Fit | `[0, 0.1045, 1, 0.7911]`: the whole painting across the picture's width, in the middle, with night above and below it |
| Lines | the first strain (bars 2 to 9) draws the clouds: the top of the long cloud in the middle, its underside back, the round cloud on the left, the round cloud on the right. The middle part (bars 10 to 17) draws the land across the lake and the lake: the mountains on the left, the far shore, the band of deep blue across the water, and the near shore on the right (the hill, the point and the bay). The return (bars 18 to 25) draws the near side: the round tree in the middle, the tall tree on the left, the edge of the meadow from right to left, and last the second tree on the left, ending on the long G. Shapes are made bolder than in the painting (the clouds as full rings, the crowns of the trees larger), and the tall tree on the left edge is moved a little in, so every light stays inside the picture |

## hallelujah: Hallelujah (Handel, died 1759)

| | |
|---|---|
| Notes | the Hallelujah chorus from Messiah, HWV 56 (1741), bars 4 to 24: the sopranos from their first "Hallelujah" to "reigneth" in bar 24, and in bars 17 to 19, where the sopranos rest, the altos ("For the Lord God omnipotent reigneth", which the altos, tenors and basses sing there). The orchestra's bars 1 to 3 are left out |
| Why not Liebestraum | the brief named Liebestraum No. 3 (Liszt) with Romeo and Juliet (Ford Madox Brown) for this place. Mutopia has no Liebestraum; the only free score found is a scan on Commons (`File:Liebesträume, S.541 (IA imslp-s541-liszt-franz).pdf`, a modern transcription), whose melody moves between the inner voices of both hands, and Commons refused most of its pages ("too many requests"), so it could not be checked note by note. The first spare of the brief, the Hallelujah chorus with The School of Athens, took its place; Liebestraum stays on the list in `docs/plan/8-more-tunes.md` |
| Checked against | the Mutopia Project's `HandelGF/HWV56/Messiah` (https://www.mutopiaproject.org/ftp/HandelGF/HWV56/Messiah/), the LilyPond files `Haendel/Oratorio/Messiah/BWchorus/vcanto.ily` (sopranos), `valto.ily` (altos) and `bassi.ily` in `Messiah-lys.zip` (source the Chrysander edition, Leipzig, Deutsche Händelgesellschaft, 1902; typeset by Nicolas Sceaux; Creative Commons Attribution 3.0; Mutopia-2009/12/15-1732), read on 2026-12-13, and the MIDI file `Messiah-45.mid` in `Messiah-mids.zip` (track 6 the sopranos, track 8 the altos, track 14 the bassi), read note by note with a small reader of our own. Every note and length as there, with three changes: bars 1 to 3 (orchestra only) are left out; in bars 17 to 19 the altos' line (D, E, F sharp, G, G, G, G, F sharp, E, D) where the sopranos rest; the last D of bar 24, a quarter, is held to the end of the bar (the quarter rest after it folded in) |
| Lengths | an eighth is 4 steps (`unit` 2, `len` 2), a sixteenth 2 (`:1`), a quarter 8, a bar of 4/4 is 32 steps; 21 bars, 672 steps. The usual gap between two lights is an eighth, so every music plays it as written (Hi-Tech at its own half speed): about 70 s in Psytrance, 73 s Trance, 78 s Techno, 81 s Rock, 87 s Jazz, 106 s Hi-Tech, 112 s Hip hop |
| Chords | one root every half bar (`chordLen` 16), our reading of the harmony with the bassi of the same source: D, G (bar 4), D, G, G, G, A, D, A, D, A, D, D, D, D, A, A, B ("For the Lord God", bar 12), D, D, B, A, D, D, D, D, D, E (the altos, bar 17), G, G, E, D, G, G, G, G, D, A (bar 22), B, A, D, D |
| Painting | The School of Athens (Scuola di Atene), Raphael (died 1520), fresco, 1509 to 1511, Stanza della Segnatura, Apostolic Palace, Vatican City |
| File page | https://commons.wikimedia.org/wiki/File:%22The_School_of_Athens%22_by_Raffaello_Sanzio_da_Urbino.jpg |
| Licence line | Public domain |
| Our file | `photos/hallelujah.jpg`, 560 x 435 px, quality 53 (44 875 bytes), made with Pillow (no metadata kept) from the 960 px copy fetched on 2026-12-13 (the original is 3820 x 2964, stitched together from vatican.va) |
| Fit | `[-0.5, -0.06, 1.92, 1.49]`: a crop. The fresco is wider than tall; at 1.92 times the picture's width the middle of the hall fills the picture: the vault and its three arches, the crowd on the top step, Plato and Aristotle in the middle and Diogenes on the steps. The gold arch of the frame, the two statues and the groups at the sides are cut off |
| Lines | each "Hallelujah" of the opening draws a piece of the hall: the far arch over Plato and Aristotle, the middle arch, the arch at the end of the vault, the pilaster on the left, the pilaster on the right, and the top step, right to left. "For the Lord God omnipotent reigneth" draws the heads of the crowd on the left; the Hallelujahs after it Plato: his left side, the hand he raises to the sky, his head, and the line between him and Aristotle; the altos draw Aristotle: his head, his shoulder, the book at his side, his right side and his feet; the next Hallelujahs Diogenes lying on the steps; and the last "reigneth" the heads of the crowd on the right, ending on the long D. Plato and Aristotle are drawn a little larger than in the fresco (1.06 times, from their feet), so their two heads read on a phone. Every line ends where the choir breathes: a rest of an eighth or more follows its last note |

## toccata: Toccata and Fugue (Johann Sebastian Bach, died 1750)

| | |
|---|---|
| Notes | the opening of the Toccata and Fugue in D minor, BWV 565, bars 1 to 7: the three mordent figures, each with its run down to D (the first an octave above the second, the third an octave below), the low pedal D and the rolled chord of bar 2, the D of bar 3, and the triplet runs of bars 4 to 7, D E C sharp, F G E, A B flat G, then all again an octave higher, ending on the A of bar 7. The hands go in octaves through most of it: we play one line, the right hand's (bar 1, bars 3 to 7) and the left hand's figure of bar 2. Left out: the inner voice of bar 3 (G, E, F sharp) and the A that leads into bar 8 |
| Checked against | the Mutopia Project's `BachJS/BWV565/ToccataFugue` (https://www.mutopiaproject.org/ftp/BachJS/BWV565/ToccataFugue/), LilyPond file `ToccataFugue.ly` (source "Bach-Gesellschaft Ausgabe, 1867", typeset by Anonymous, public domain, Mutopia-2011/09/11-1780), read on 2026-12-13, and the MIDI file `ToccataFugue.mid` from the same page (track 1 the right hand, track 2 the left hand, track 3 the pedal), read note by note with a small reader of our own. Every note as there, with these changes: the ornament on each opening A is written out as A G A (a mordent, as the opening is usually played; the source prints a short trill sign, `\prall`, and its MIDI plays the plain A; the Bach-Gesellschaft scan itself was not checked); the rolled chord of bar 2 (left hand C sharp, E, G, right hand B flat, C sharp, E, over the pedal D) is played one note after the other, as its arpeggio sign asks; the Adagio's lengths are as played (see Lengths). B flat is written as A sharp |
| Lengths | a note of a triplet in bars 4 to 7 is 4 steps (`unit` 2, `len` 2), a sixteenth 6 (`:3`), so a bar of 4/4 is 96 steps and each half bar is three game bars; 600 steps in all. The Adagio of bars 1 to 3 is written as played: the mordent's two quick notes 2 steps each (`:1`), the held A 8, the quick notes of each run (64ths and 32nds in the score) 4 steps each, at the speed of the triplets; each figure, the pedal D with the chord, and bar 3 take half a bar (48 steps), the fermata rests shortened to 4 to 12 steps. The A at the fermata of bar 5 is held over the rest after it (42 steps, the bar keeps its length); the A of bar 7 is held 36 steps to end the tune. The usual gap is a triplet note, so every music plays it as written (Hi-Tech at its own half speed): about 62 s in Psytrance, 65 s Trance, 69 s Techno, 73 s Rock, 78 s Jazz, 95 s Hi-Tech, 100 s Hip hop |
| Chords | one root every half bar (`chordLen` 48), our reading of the harmony with the pedal and the left hand of the same source: D for the three figures, D for the pedal D under the rolled chord, D for bar 3, D, D for bar 4, A, A for bar 5 (the B flat over A), D, D for bar 6, A, A for bar 7 (the last only half used) |
| Painting | The Night Watch (Militia Company of District II under the Command of Captain Frans Banninck Cocq), Rembrandt (died 1669), 1642, Rijksmuseum, Amsterdam (SK-C-5) |
| File page | https://commons.wikimedia.org/wiki/File:La_ronda_de_noche,_por_Rembrandt_van_Rijn.jpg |
| Licence line | Public domain |
| Our file | `photos/toccata.jpg`, 560 x 456 px, quality 77 (44 970 bytes), made with Pillow (no metadata kept) from the 960 px copy fetched on 2026-12-13 (the original is 14168 x 11528) |
| Fit | `[-0.4896, -0.6042, 2.0, 1.6271]`: a crop. The painting is wider than tall; at twice the picture's width the middle of the company fills the picture: the girl in gold on the left, Captain Banninck Cocq in black with his red sash and white collar, and Lieutenant van Ruytenburch in gold beside him, from their heads to their feet. The banner, the drummer, the pikes and the men at the sides are cut off |
| Lines | the first mordent figure draws the captain's head and hair, the second the lieutenant's head and the long hair at his collar, the third the girl in gold (her dress, her shoulders and her head); the pedal D and the rolled chord draw the captain's red sash, from his shoulder down across his chest; the run of bars 3 to 5 draws the captain from his collar down his side, round both legs and feet and up the other side, ending on the long A; the run of bars 6 and 7 draws the lieutenant the same way, ending on the last A. Their hats are left out: the heads are drawn with their hair. Every line ends on a held note (12 to 42 steps) |

## air-on-g: Air on the G String (Johann Sebastian Bach, died 1750)

| | |
|---|---|
| Notes | the Air, the second movement of the Orchestral Suite No. 3 in D, BWV 1068: the first violins' melody in its own key, D (the name "on the G String" comes from August Wilhelmj's arrangement of 1871 and is the one most people know). Bars 1 to 5, then bar 7 (the second ending; in the first violins it is the same as bar 6), then bars 14 to 19, ending on the long D. Bars 8 to 13 are left out, so the tune keeps about a minute |
| Checked against | the Mutopia Project's `BachJS/BWV1068/bach-air` (https://www.mutopiaproject.org/ftp/BachJS/BWV1068/bach-air/), LilyPond file `bach-air-notes.ly` in `bach-air-lys.zip` (source the Bach-Gesellschaft edition, typeset by jeff covey, Creative Commons Attribution-ShareAlike 3.0, Mutopia-2008/10/28-242), read on 2026-12-13, and the MIDI files `bach-air-violin1.mid` and `bach-air-continuo.mid` in `bach-air-mids.zip`, read note by note with a small reader of our own. Every note and length of the first violins as there, with these changes: the two grace notes of bar 2 (the F sharp before the E, the B before the A) are left out, and the trill on the C sharp of bar 19 is played as a plain C sharp |
| Lengths | a sixteenth is 4 steps (`unit` 2, `len` 2), a thirty-second 2 (`:1`), a quarter 16, a bar of 4/4 is 64 steps; 12 bars, 768 steps. The opening F sharp is a whole note and an eighth (`F#5:36`). The usual gap is a sixteenth, so every music plays it as written (Hi-Tech at its own half speed): about 79 s in Psytrance, 83 s Trance, 89 s Techno, 93 s Rock, 99 s Jazz, 121 s Hi-Tech, 128 s Hip hop |
| Chords | one root every quarter (`chordLen` 16): the continuo's bass note at each quarter of the same source, the walking bass of the Air. Bars 1 to 5: D, C#, B, A; G, G#, A, G; F#, E, D#, B; E, D, C#, A; D, C#, B, G#; bar 7: A, E, A, A; bars 14 to 19: F#, G, G#, A; A#, B, E, D; C#, A, D, C; B, A, G, F#; E, D, C#, D; A, A, D, D |
| Painting | The Milkmaid (Het melkmeisje), Johannes Vermeer (died 1675), about 1660, Rijksmuseum, Amsterdam |
| File page | https://commons.wikimedia.org/wiki/File:Johannes_Vermeer_-_Het_melkmeisje_-_Google_Art_Project.jpg |
| Licence line | Public domain |
| Our file | `photos/air-on-g.jpg`, 500 x 560 px, quality 75 (44 512 bytes), made with Pillow (no metadata kept) from the 960 px copy fetched on 2026-12-13 (the original is 4000 x 4485, from Google Arts & Culture) |
| Fit | `[-0.3468, -0.2823, 1.5484, 1.7355]`: a crop. The painting is taller than wide; at 1.55 times the picture's width the milkmaid fills the picture, from her head down to her apron, with the jug she pours from, the bowl and the bread on the table. The window, the basket on the wall, the foot warmer and the foot of the table are cut off |
| Lines | the long opening F sharp and its turn draw the milkmaid's head and hair (her white cap is left out: her head is drawn with its hair); bar 3 draws her shoulders and back; bar 4 her right arm down to the jug; bars 5 and 7 the jug she pours from; bars 14 and 15 her bare forearm under it; bar 16 the bowl; the end of bar 16 and bar 17 the bread on the table; the end of bar 17 and the start of bar 18 the milk running into the bowl; and the end of bar 18 and bar 19 her blue apron, down one side, along the foot and up the other, ending on the long D. Every line ends on a held note (16 to 36 steps) |

## hungarian-dance: Hungarian Dance No. 5 (Johannes Brahms, died 1897)

| | |
|---|---|
| Notes | Hungarian Dance No. 5 in F sharp minor, WoO 1 (published 1869), Allegro: its theme, bars 1 to 24, in the low voice (bars 1 to 8), then high with its run of sixteenths (bars 9 to 16), then an octave up (bars 17 to 24), ending on F sharp before the music moves on in bar 25: 71 notes. The top line |
| Checked against | the piano solo version by Moritz Moszkowski (died 1925), Augener's Edition, plate 14206, copyright 1911 by Augener Limited, in the scan "21 Hungarian Dances (Piano), WoO 1" on Wikimedia Commons (https://commons.wikimedia.org/wiki/File:21_Hungarian_Dances_(Piano),_WoO_1_(IA_imslp-hungarian-dances-piano-woo-1-brahms-johannes).pdf, from the Internet Archive's `imslp-hungarian-dances-piano-woo-1-brahms-johannes`, licence line: Public domain): No. V, printed page 22 (page 21 of the PDF), read note by note on the 1920 px page image on 2026-12-13, with pages 23 and 24 of the print for what follows and for the theme's return (no Mutopia or other typeset free score of No. 5 was found). Every note and length of the top line as there, with these changes: where the melody moves in thirds or octaves (bars 5, 9 to 11, 17 to 21) the upper note; in bar 16 the F sharp and the top note of the sf chord after it (F sharp, two octaves up), then the eighth rest; E sharp is written as F |
| Lengths | a sixteenth is 4 steps (`unit` 4, `len` 1), an eighth 8 (`:2`), a dotted quarter 24 (`:6`), a half note 32 (`:8`); a bar of 2/4 is 32 steps; 768 steps in all. With `unit` 2 the tune would be 384 steps, under the 420 a pack tune needs, and the game would play it at half speed anyway (its usual gap is a sixteenth) |
| Chords | one root every quarter (`chordLen` 16), our reading of the harmony with the left hand of the same source (bass and chord on each beat): bars 1 to 8 F#, F#, F#, F#, C#, C#, F#, F#, B, B, F#, F#, C#, C#, F#, F# (the chords of bars 3 and 11 are E sharp diminished sevenths, read as C#); bars 9 to 16 F#, F#, F#, F#, C#, C#, F#, F#, D, E, B, A, C#, C#, F#, F#; bars 17 to 24 as bars 1 to 8 |
| Painting | The Gleaners (Des glaneuses), Jean-François Millet (died 1875), 1857, Musée d'Orsay, Paris |
| File page | https://commons.wikimedia.org/wiki/File:Jean-François_Millet_-_Gleaners_-_Google_Art_Project_2.jpg |
| Licence line | Public domain |
| Our file | `photos/hungarian-dance.jpg`, 560 x 419 px, quality 78 (44 777 bytes), from the 960 px copy fetched on 2026-12-13, made with Pillow 13 (Python, Lanczos resize, optimized JPEG, no metadata): there is no `sips` in the cloud |
| Fit | `[-0.05, 0.0885, 1.1, 0.823]`: the painting at 1.1 times the picture's width, a thin strip of empty field cut off at each side, so the three women are larger; the bands above and below stay night |
| Lines | the low theme draws the background: the two haystacks on the left, the loaded cart, and the horizon with the far haystack; the high theme draws the woman on the left (her hand reaching to the ground, her arm, her head, her back) and, with its run of sixteenths, the woman in the middle bent low (hand, arm, head, back, skirt, feet), then the straw at her back on the sf chord; the theme an octave up draws the standing woman on the right (head, back, skirt) and ends on her arm and the sheaf in her hand. Their heads are drawn as heads, without the caps and scarves they wear: our lines add no head covering |

## wedding-march: Wedding March (Felix Mendelssohn, died 1847)

| | |
|---|---|
| Notes | the Wedding March from the music to A Midsummer Night's Dream, Op. 61 (1843), No. 9, in C major: its theme, bars 6 to 13 (with the first ending), its middle part, bars 19 to 26, and the theme again, bars 27 to 34 (with the first ending, where it turns to A at the end of bar 32): 84 notes. The top line |
| Checked against | the Mutopia Project's `Mendelssohn-BartholdyF/O61/Sommernachtstraum-wedding-march` (https://www.mutopiaproject.org/ftp/Mendelssohn-BartholdyF/O61/Sommernachtstraum-wedding-march/), the organ transcription by Théodore Dubois (died 1924) after Durand & Cie., Paris, plate D. & F. 9516 (about 1909), typeset by Alexander Brock, Creative Commons Attribution-ShareAlike 4.0, Mutopia-2017/10/24-2198, read on 2026-12-13: the LilyPond file `Sommernachtstraum-wedding-march.ly` and the MIDI file LilyPond made from it (`Sommernachtstraum-wedding-march.mid`, repeats written out, so its bars 6 to 13, 26 to 33 and 34 to 41 are the printed bars above), read note by note with `tools/midi-notes.js`. Every note and length of the top line as there, with these changes: the fanfare of bars 1 to 5 (triplets, which the 16 step grid cannot hold) is left out; the eighth chord after the dotted quarter B in bars 6, 10, 27 and 31 has no B at its top (its top note F sharp is an inner voice), so the B is held as a half; the trill and the two grace notes of bars 8, 12, 29 and 33 are left out; the staccato quarters of bars 7, 11, 20, 22, 28 and 32 and the staccato eighths of bars 9 and 30 are played at their written lengths; the top note of every chord. Bars 14 to 18 (the first ending's link back to the theme and the second ending) are left out |
| Lengths | a sixteenth is 2 steps (`unit` 2), a quarter 8 (`len` 4), a half note 16 (`:8`), a bar of 4/4 is 32 steps; 768 steps in all |
| Chords | one root every half bar (`chordLen` 16), our reading of the harmony with the left hand and the pedal of the same source: the theme A, B, E, D, G, G, C, C, A, B, E, D, G, G, G, C; the middle part C, C, G, G, C, C, G, G, C, C, F, F, D, D, G, G; the theme again as the first time |
| Painting | The Arnolfini Portrait, Jan van Eyck (died 1441), 1434, The National Gallery, London (NG186) |
| File page | https://commons.wikimedia.org/wiki/File:Van_Eyck_-_Arnolfini_Portrait.jpg |
| Licence line | Public domain |
| Our file | `photos/wedding-march.jpg`, 409 x 560 px, quality 88 (44 215 bytes), from the 960 px copy fetched on 2026-12-13, made with Pillow 13 (Python, Lanczos resize, optimized JPEG, no metadata): there is no `sips` in the cloud |
| Fit | `[0.1348, -0.035, 0.7304, 1.0]`: the whole painting, as tall as the picture, raised by 0.035 so the dog's feet stay above 0.96; a thin band of the ceiling is cut off at the top, and the bands left and right stay night |
| Lines | the theme draws the man's tall hat, his face under it, the round mirror on the wall and the chandelier; the middle part draws his long cloak, then her green dress with its train; the theme again draws her head with her hair coiled at both temples (no head covering: our lines leave out her veil), the little dog, and ends on their joined hands. Four lines end on a quarter, three of them before a rest, so there is still time to lift |

## winter: Winter (Antonio Vivaldi, died 1741)

| | |
|---|---|
| Notes | L'inverno (Winter), Concerto No. 4 of Il cimento dell'armonia e dell'inventione, Op. 8 (The Four Seasons, 1725), first movement, Allegro non molto: its famous opening, bars 1 to 11, where the cello, the viola, the second violins and then the solo violin with the first violins come in one after another on shivering repeated eighths, then the solo violin's line of bars 47 to 56 (section D, "Piano"), which falls in held notes from E flat to E: 119 notes. The top line |
| Checked against | the Mutopia Project's `VivaldiA/O8/winter` (https://www.mutopiaproject.org/ftp/VivaldiA/O8/winter/), LilyPond files `winter-lys.zip` (`winter1.ly` the solo violin, `winter1a.ly` and `winter1b.ly` the violins, `winter1c.ly` the viola, `winter1d.ly` the cello, `winter-score.ly`; source "Performers' Facsimiles", typeset by an anonymous volunteer, Creative Commons Attribution-ShareAlike 3.0, Mutopia-2010/02/08-351), read on 2026-12-13, and the MIDI file LilyPond made from it (`winter-score.mid` in `winter-mids.zip`), read note by note with `tools/midi-notes.js`. Every note and length of the top line as there, with these changes: in bars 1 to 11 the top line is the highest part playing (bar 1 the cello alone, bar 2 the viola, bar 3 the second violins, bars 4 to 11 the solo violin with the first violins), without the trill the solo has on each note; in bars 47 to 55 the solo's measured tremolo (thirty-seconds on one note, two notes at once in bars 47 to 53) is played as one held note of the same length, the upper note; the tune ends on the first quarter of bar 56, where the tutti comes back. Bars 12 to 46 (the solo's runs in thirty-seconds, too quick for a finger) are left out. B flat is written as A sharp, D flat as C sharp, E flat as D sharp, A flat as G sharp |
| Lengths | an eighth is 4 steps (`unit` 2, `len` 2), a half note 16 (`:8`), a bar of 4/4 is 32 steps; 648 steps in all |
| Chords | one root every half bar (`chordLen` 16), our reading of the harmony with the cello and viola of the same source (and its figured bass): for the opening the cello's notes, F, F, F, F, E, F, F, F, F, F#, G, two each; for bars 47 to 55 C, D, G, G, C, A# (B flat), D# (E flat), C, A#, G#, D#, F, C, C#, C, C, C, C, and C for the last note |
| Painting | The Hunters in the Snow (Winter), Pieter Bruegel the Elder (died 1569), 1565, Kunsthistorisches Museum, Vienna |
| File page | https://commons.wikimedia.org/wiki/File:Pieter_Bruegel_the_Elder_-_Hunters_in_the_Snow_(Winter)_-_Google_Art_Project.jpg |
| Licence line | Public domain |
| Our file | `photos/winter.jpg`, 560 x 398 px, quality 51 (44 927 bytes), from the 960 px copy fetched on 2026-12-13, made with Pillow 13 (Python, Lanczos resize, optimized JPEG, no metadata): there is no `sips` in the cloud |
| Fit | `[-0.165, 0.0821, 1.176, 0.8358]`: the painting is wider than the picture; at 1.18 times its width the inn on the far left is cut off, and the trees, the hunter, the pond and the mountains on the right all fit. The picture's top and bottom bands stay night |
| Lines | the opening draws the big tree in front, the second tree, the hunter with his pole (a coat, two legs, his hat), the third and the fourth tree, and the skating pond; the solo line draws the far plain rising into the jagged mountains, then the snowy hill going down to the right under the hunters' feet, ending on the E. The opening is all eighths, so its six lines end on short notes; each next line starts at most 0.19 of the picture away |
