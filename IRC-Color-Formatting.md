Most IRC clients will accept <a href="http://en.wikipedia.org/wiki/Caret_notation">Caret Notation</a> for formatting IRC text.

<font size="+2">Colors </font>

A new method has been created, to where, when defining a string you can simply:

    code.color('<color here>/<background color here>', 'string here')

In the <color here> section, replace that with one of these: white, black, blue, green, red, brown, purple, orange, yellow, lime, teal, aqua, royal, pink, grey, or silver. as the same, for the <background color here>, replace with a color from above.
Note, you can also just include the foreground color, and not the background color:

    code.color('<color here>', myvariable)

example:

    code.color('red', 'Oh no! something went wrong here!')

Other stylizing methods? Sure!:
**bold**
    
    code.bold('string')
    code.bold(myvar)

_Italic_

    code.italic('string')
    code.italic(myvar)

or, underlined

    code.underline('string')
    code.underline(myvar)

Also note, you can inset methods like so:
    
    code.color('red', code.bold(myvar))

etc.

Old method:
The general formula for colors are ^CN,M. 
^C is \x03, N will be the text (foreground) color, M a background color. A background color is not always included. If no background color is set the recieving client uses a default background color (white). Additionally you can use color 99 to indicate a transparent color.

<font size="+1">color codes</font>
00 white,
01 black,
02 blue (navy),
03 green,
04 red,
05 brown (maroon),
06 purple,
07 orange (olive),
08 yellow,
09 light green (lime),
10 teal (a green/blue cyan),
11 light cyan (cyan) (aqua),
12 light blue (royal),
13 pink (light purple) (fuchsia),
14 grey,
15 light grey (silver)

Example:
Red writing blue background would be
code.reply("\x030402Example\x03")

<a href="https://github.com/Liamraystanley/Code/wiki/">Home</a>