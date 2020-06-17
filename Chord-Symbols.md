In VexFlow, chord change modifiers can be added to notes, in a similar way to accidentals, ornaments, and other note modifiers.  For an introduction to modifiers, see:

https://github.com/0xfe/vexflow/wiki/The-VexFlow-Tutorial#step-3-all-about-modifiers

To create a chord symbol and add it to a note [ [run](https://jsfiddle.net/AaronDavidNewman/bpg6ow3n/)]

```javascript
 var chord1 = new VF.ChordSymbol().addText('F7');
// ...
notes[0].addModifier(0,chord1);
```
That looks fine, but not really.  We could have done that with plain text.  Chord symbols are capable of formatting musical symbols (glyphs) and ordinary text in various ways.  The simplest way to do this is to create some text that contains a mix of musical symbols and text, and let the logic sort it out.  We do this with `addGlyphOrText`:

``` javascript
 var chord2 = new VF.ChordSymbol()
    .addGlyphOrText('Bb')
    .addGlyphOrText('-7', { symbolModifier: VF.ChordSymbol.symbolModifiers.SUPERSCRIPT});
```



