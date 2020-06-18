## Introduction
In VexFlow, the chord change module can create chord change symbols, like you'd see in a jazz or pop fake book.  To do this, it formats musical symbols (glyphs) from the rendering engine along-side ordinary text.  In order to do _that_, it needs to know some detailed information about the text font you're using.  So chord changes will work best if you use one of the fonts that VexFlow knows about.  Instructions for adding additional text fonts can be found at the end of the section.

## Fallback fonts
First we'll create a couple of chord symbols using the ugly, browser-save fonts.

To create a chord symbol and add it to a note [ [run](https://jsfiddle.net/AaronDavidNewman/bpg6ow3n/)]

```javascript
 var chord1 = new VF.ChordSymbol().addText('B').addGlyph('b').addText('7',{ symbolModifier:VF.ChordSymbol.symbolModifiers.SUPERSCRIPT });
// ...
notes[0].addModifier(0,chord1);
```
That looks fine, but not really.  We could have done that with plain text.  Chord symbols are capable of formatting musical symbols (glyphs) and ordinary text in various ways.  The simplest way to do this is to create some text that contains a mix of musical symbols and text, and let the logic sort it out.  We do this with `addGlyphOrText` [ [run](https://jsfiddle.net/AaronDavidNewman/sfk6p0am/)]:

``` javascript
 var chord2 = new VF.ChordSymbol()
    .addGlyphOrText('Bb')
    .addGlyphOrText('-7b5', { symbolModifier: VF.ChordSymbol.symbolModifiers.SUPERSCRIPT});
```
We could also have explicitly added the text and glyphs:
``` javascript
    .addText('B').addGlyph('flat');
```

The Chord Symbols module supports chord 15 symbols: 
`+-()b#/`
result in the expected symbols, and they can also be called out with `addGlyph`:
`'diminished', 'halfDiminished', 'leftParenTall', 'rightParenTall', 'majorSeventh', 'leftBracket', 'rightBracket'`,
in addition to those mentioned above.


## WebFonts
The Chord Symbol module supports 2 text fonts at the time of this writing.  The one used depends on the engraving (music) font:  If you use Petaluma, the default font is 'PetalumaScript', which is the sister text font provided by Steinburg Media.  Bravura and Gonville music fonts default to RoboSlab, one of the web fonts provided by Google Fonts.  Both are provided under the SIL Open Font License.

To use the font in your application, just add the css to download the font to the web page that displays your music.  

``` css
@font-face {
  font-family: 'petaluma_script';
  src: url('https://aarondavidnewman.github.io/Smoosic/build/styles/fonts/petalumascript-webfont.woff2') format('woff2'),
    url('https://aarondavidnewman.github.io/Smoosic/build/styles/fonts/petalumascript-webfont.woff') format('woff');
  font-weight: normal;
  font-style: normal;
}

@font-face {
    font-family: 'robotoSlab';
    src: url('https://aarondavidnewman.github.io/Smoosic/build/styles/fonts/robotoslab-webfont.woff2') format('woff2'),
         url('https://aarondavidnewman.github.io/Smoosic/build/styles/fonts/robotoslab-webfont.woff') format('woff');
    font-weight: 500;
    font-style: normal;
}

```
Now we'll try again [ [run](https://jsfiddle.net/AaronDavidNewman/sfk6p0am/)]:

That looks better!  Now that we have fonts with some good formatting, we can do some more practical applications.
But it still looks kind of _meh_.  To fix this, we need a better font.

## Stacking
The last few examples show a superscript.  As you'd expect, `VF.ChordSymbol.symbolModifiers.SUBSCRIPT` gives you subscript.  If you do superscript immediately followed by a subscript, the logic will align them vertically and stack them [ [run](https://jsfiddle.net/AaronDavidNewman/dtsgq087/)]:




