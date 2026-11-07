# Music, ornaments, and contours

The project studies the cantillation accents (*te'amim*) as a musical system. Its proposed musical readings follow the author's application of Suzanne Haïk-Vantoura's deciphering key. The chapter scores and visualizations make the resulting patterns available for inspection and comparison.

## Browse scores by book

The [Hebrew Bible volume directory](https://stenagmois-byte.github.io/SimHebrew-Concordance/musicscores/index.html) organizes chapter materials by biblical book. The repository includes MuseScore (`.mscz`) and MusicXML (`.xml`) files, alongside interactive chapter contour pages. Audio is available for many chapters and verses.

## Ornaments by pitch

The [Ornaments by Pitch](https://stenagmois-byte.github.io/SimHebrew-Concordance/ornament_usage_by_pitch.html) view groups accent patterns by their reciting pitch. Chapter links show the ornament in its surrounding Hebrew text and can lead to a corresponding contour view.

## Motif Concordance

The Motif Concordance searches recurring note patterns across the corpus. It is intended for finding related musical sequences in different verses and books.

### Example: trace a motif from a contour page

1. Open [Psalms 136](https://stenagmois-byte.github.io/SimHebrew-Concordance/musicscores/The%20Psalms/PSALMS_136_matrix.html#PSALMS_136_024) and go to verse 24.
2. The left-hand contour is **E4 F#4 A4**. Click that contour to select it; the **Search Motifs** button changes to show the selected sequence.
3. Click the button to open the Motif Concordance with the notes filled in. The page starts filtered to Psalms; choose **All Books** to compare the sequence across the canon, or choose a book badge to narrow the results.

This is a useful way to investigate the distinctive F#4 in this chapter. The source score assigns F#4 to four consecutive syllables in Psalm 136:24, which the contour view compresses to one F#4 step between E4 and A4. In the current chapter data, those four syllables are the only F#4 entries in Psalm 136. The three-note sequence itself is not globally rare: the motif index currently lists it 583 times across the corpus, including 359 Psalm occurrences. Those are motif-window counts, not counts of distinct verses.

The motif search can also be entered manually, but starting from a contour page supplies the note sequence directly and avoids transcription mistakes. Its index searches windows of **3 to 5 notes**; it does not search complete one- or two-note shapes.

## Reconciliation Matrix

The [Reconciliation Matrix](https://stenagmois-byte.github.io/SimHebrew-Concordance/reconciliation_matrix.html) groups complete phrase shapes by structural context and compares prose with poetry. Sharps are ignored when grouping diatonic shapes. A linked shape opens a list of matching segments with book, verse, original contour, and English text.

The displayed percentage is calculated separately for prose and poetry. Within each structural tier, the count for a shape is divided by the total phrase segments of that same text type and tier. The percentage filter can show shapes above a chosen threshold in either prose or a selected text type.

### Example: find a one-note phrase

Genesis 1:3 is a useful short-contour example. Its right-hand segment reduces to **[ E4 ]**, accompanying “And there was light.” The contour has repeated syllables on that pitch; the compact shape records the change in pitch, so the repeated E4s appear as a single note in the shape.

The Motif Concordance will not find this one-note shape because it indexes only 3–5-note windows. Use the [Reconciliation Matrix](https://stenagmois-byte.github.io/SimHebrew-Concordance/reconciliation_matrix.html) instead, then follow the **E4** link in the “Returning to the tonic” tier. Or open the [matching prose occurrences directly](https://stenagmois-byte.github.io/SimHebrew-Concordance/reconciliation_occurrences.html?shape=E4&context=Returning%20to%20the%20tonic&mode=prose).

## Looking for patterns not yet noticed

The data can be explored for unusual pitches, very short contours, patterns concentrated in one book, or shapes that recur in unexpected contexts. A useful request names the scope (a book, chapter, or all 929 chapters) and the kind of surprise to look for. Ask for the Hebrew reference, the observed note sequence, counts within the book and across the corpus, and the source rows or page link. This keeps a measured observation separate from an interpretation of what the pattern means.

## Interpretation

These tools expose patterns in the project's data; they do not settle the history or performance of ancient music. The author presents a musical interpretation for investigation, and users may compare it with other readings of the accents and text.

## Issue
Note on Mid-Verse Accents: In digitized Hebrew texts, Unicode character U+05BD is used for both Silluq (verse-ending tonic) and Meteg (phonetic stress). On mid-verse words containing U+05BD, our musical score and audio preserve the correct melodic contour (treating the mark as a Meteg accent), whereas automated trope counters on this site may register it as a Silluq. For further discussion, see the introduction in our published volumes. This anomalous count of ornaments by reciting note needs to be addressed at the syllable level. In the current Oracle database, this requires regeneration of the syllables to correct. (Last regeneration was July 2026.) A lighter online design is being considered. The music scores and contours sidestep this issue. The metegs are generally ignored.