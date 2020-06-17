In VexFlow, chord change modifiers can be added to notes, in a similar way to accidentals, ornaments, and other note modifiers.  For an introduction to modifiers, see:

https://github.com/0xfe/vexflow/wiki/The-VexFlow-Tutorial#step-3-all-about-modifiers

To create a chord symbol and add it to a note:
` var chord1 = new VF.ChordSymbol().addText('F7');`
`...`
 `notes[0].addModifier(0,chord1);`
