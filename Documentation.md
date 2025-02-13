# technical documentation

## Phoneme
![](https://www.internationalphoneticassociation.org/sites/default/files/IPA2005_3000px.png)

### Linguisitic contextualisation
#### What is a phoneme ?

A phoneme is the smallest unit of sound in a language that can distinguish one word from another. In phonology, phonemes are categorized as a set of sounds that are perceived as distinct from each other, even if they may sound slightly different depending on the language or accent.

Phonemes can be further classified into consonants and vowels, which represent different sound categories in spoken language. A consonant phoneme is produced by obstructing the flow of air in some way, whereas a vowel phoneme is produced with an open vocal tract.


#### What are diacritics ?

Phonemes can be modified with diacritics to represent features such as nasalization, lengthening, or stress. A diacritic is a mark added to a phoneme to indicate a change in sound, which does not alter its basic identity but adds additional phonetic information.

For instance, the phoneme /a/ can become /ã/ with a nasalization diacritic, indicating a nasalized vowel sound.

### Phonem data structure

The properties of a phoneme are : 
* IPA (str)
* Sound (Audio file)
* Romanization (str)
* Diacritic(ex : Diacritic.EJECTIVE)
* Supra-segmental (ex: SupraSegmental.LONG)
* Tone (ex : Tone.MID)
* AccentContour (ex : accentContour.RISING)
* PlaceOfArticulation (ex: .PALATAL)
* MannerOfArticulation (ex: .CLICK)
* Voicing (ex: Voiceless) 
* Mechanism (ex: Non-Pulmonic)
* Sonorance (ex: Obstruent)
* Type (ex: voyelle)
* Modifier (ex : voiceless epiglottal fricativ)

cf : 
https://phoible.github.io/conventions/
