## Introduction
In VexFlow, the chord change module can create chord change symbols, like you'd see in a jazz or pop fake book.  To do this, it formats musical symbols (glyphs) from the rendering engine along-side ordinary text.  In order to do _that_, it needs to know some detailed information about the text font you're using.  So chord changes will work best if you use one of the fonts that VexFlow knows about.  Instructions for adding additional text fonts can be found at the end of the section.

## Fallback fonts
First we'll create a couple of chord symbols using the ugly, browser-save fonts.

To create a chord symbol and add it to a note:

```javascript
 var chord1 = new VF.ChordSymbol().setFontSize(14).
  .addText('B')
  .addGlyph('b')
  .addText('7',{ symbolModifier:VF.ChordSymbol.symbolModifiers.SUPERSCRIPT })
  .addGlyph('b',{ symbolModifier:VF.ChordSymbol.symbolModifiers.SUPERSCRIPT });
  .addText('5',{ symbolModifier:VF.ChordSymbol.symbolModifiers.SUPERSCRIPT });
  // ...
  notes[0].addModifier(0,chord1);
```
What we just did was tell Vex to create a chord with three symbols: the letter 'B' for the text, the glyph corresponding with the accidental flat, and the number 7 in superscript. [ [run](https://jsfiddle.net/AaronDavidNewman/bpg6ow3n/)]

The second chord in this example shows ho you can save some typing, and let the logic choose symbols and text.  So the equivalent code would be:

```javascript
 var chord2 = new VF.ChordSymbol()
  .addGlyphOrText('Bb')
  .addGlyphOrText('7b5',{ symbolModifier:VF.ChordSymbol.symbolModifiers.SUPERSCRIPT });
  // ...
  notes[1].addModifier(0,chord2);
```

The logic automatically uses the flat symbol for 'b' and text for evertything else.  
The Chord Symbols module supports 15 symbols at present: 
`+-()b#/`
result in the expected symbols, and these can also be specified explicitly with `addGlyph`:
`'diminished', 'halfDiminished', 'leftParenTall', 'rightParenTall', 'majorSeventh', 'leftBracket', 'rightBracket'`,
in addition to those mentioned above.

## WebFonts
What we've done so far looks kind of 'meh.  The built-in browser fonts won't scale well, and will have rendering problems with more complex formatting. 
 The Chord Symbol module supports 2 external text fonts at the time of this writing.  The default font used depends on the engraving (music) font:  If you use the music font Petaluma, the default text font is 'PetalumaScript' (both provided by Steinburg Media).  Bravura and Gonville music fonts default to RoboSlab, one of the web fonts provided by Google Fonts.  Both are provided under the SIL Open Font License [ [read more](https://www.smufl.org/fonts/)].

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




