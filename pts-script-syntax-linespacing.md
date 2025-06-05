# LINESPACING

## LINESPACING *literal\_number\_or\_expression*

***

*spacing\_data* must be any of the following values:

* &#49;.0 (or **SINGLE**)
* &#49;.1
* &#49;.2
* &#49;.3
* &#49;.4
* &#49;.5
* &#49;.6
* &#49;.7
* &#49;.8
* &#49;.9
* &#50;.0 (or **DOUBLE**)

It means the **number of lines to skip**:

**&#49;.0** means normal line spacing.

**&#50;.0** means leave a single blank between lines, as if [BLANK](<pts-script-syntax-blank>) had been issued in between each [EOL](<pts-script-syntax-eol>).

**&#49;.x** is between the two, of course. Note that any banner colour *will* fill in the gaps left by such spacing, just as it does for [BLANK](<pts-script-syntax-blank>).

***

**Example:**

LINESPACING 2
