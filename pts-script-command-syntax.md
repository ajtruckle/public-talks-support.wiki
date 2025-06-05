# Script Command Syntax

A description of all the supported scripting commands follows.

General things to be aware of:

1. An optional item is enclosed in **\[\]**. An example would be **\[FROM\]**, which means that the word **FROM** is optional.
1. Unless otherwise stated, **extra text** appearing on a line **after** details required by the command are **ignored**.
1. Lines containing **unknown** commands are **ignored**.

![Note Icon](<lib/IMG\_Note.png>)See the [notes](<pts-script-command-syntax#LITERAL\_TEXT\_VARIABLES\_QUOTES>) at the end of this help topic for information about **using literal text, variables and quotes**.

***

## Supported Custom Script Commands

* [ALIGN](<pts-script-syntax-align>)
* [BANNER](<pts-script-syntax-banner>)
* [BLANK](<pts-script-syntax-blank>)
* [COLOR / COLOUR](<pts-script-syntax-colour>)
* [CONG\_MEET\_TIME](<pts-script-syntax-congmeettime>)
* [CUSTOMDATE](<pts-script-syntax-date>)
* [CUSTOMDATE\_FIELD](<pts-script-syntax-field#CUSTOMDATE\_FIELD>)
* [CUSTOMDATE\_ENDDATE](<pts-script-syntax-date>)
* [CUSTOMDATE\_STARTDATE](<pts-script-syntax-date>)
* [CUSTOMDATE\_TODAY](<pts-script-syntax-date>)
* [ENDPAGE](<pts-script-syntax-endpage>)
* [EOL](<pts-script-syntax-eol>)
* [FIELD](<pts-script-syntax-field>)
* [FONT](<pts-script-syntax-font>)
* [HIGHLIGHT](<pts-script-syntax-highlight>)
* [IF](<pts-script-syntax-if>)
* [IMAGE](<pts-script-syntax-image>)
* [INCLUDE](<pts-script-syntax-include>)
* [LINESPACING](<pts-script-syntax-linespacing>)
* [LONGDATE](<pts-script-syntax-date>)
* [LONGDATE\_ENDDATE](<pts-script-syntax-date>)
* [LONGDATE\_FIELD](<pts-script-syntax-field#SHORT\_LONG\_DATE\_FIELD>)
* [LONGDATE\_STARTDATE](<pts-script-syntax-date>)
* [LONGDATE\_TODAY](<pts-script-syntax-date>)
* [LOOKUP\_FIELD](<pts-script-syntax-lookupfield>)
* [LOOP](<pts-script-syntax-loop>)
* [LOOP AS](<pts-script-syntax-loopas>)
* [LOOP SQL](<pts-script-syntax-loopas>)
* [NOHIGHLIGHT](<pts-script-syntax-highlight>)
* [PARAGRAPH](<pts-script-syntax-text>)
* [REQUIRES](<pts-request-user>)
* [SEPARATOR](<pts-script-syntax-separator>)
* [SHORTDATE](<pts-script-syntax-date>)
* [SHORTDATE\_ENDDATE](<pts-script-syntax-date>)
* [SHORTDATE\_FIELD](<pts-script-syntax-field#SHORT\_LONG\_DATE\_FIELD>)
* [SHORTDATE\_STARTDATE](<pts-script-syntax-date>)
* [SHORTDATE\_TODAY](<pts-script-syntax-date>)
* [TAB](<pts-script-syntax-tab>)
* [TAB SET](<pts-script-syntax-tabset>)
* [TALK\_THEME](<pts-script-syntax-talktheme>)
* [TEXT](<pts-script-syntax-text>)
* [TIME\_FIELD](<pts-script-syntax-field#TIME\_FIELD>)
* [VARIABLE\_FIELD](<pts-script-syntax-field#VARIABLE\_FIELD>)

***

## Literal Text, Variables \& Quotes

In several places **field names** and **pieces of literal text** can be used. The parser tries to be flexible in how it accepts the text, but there **are limits**. Unless otherwise explicitly stated, here are the rules where text is concerned:

**Text**

* Text does not have to be enclosed in quotes. If it is not, the whole of the text up to the end of the line is assumed to be the text.
* If text begins with a quote but has no other quotes, it is accepted after stripping off the quote.
* If text has a quote at the end or in the middle but no beginning quote, the whole line is used as is, quotes and all.
* If text has quotes around the first part of it but then has further text after it, the extra text after the quoted part is ignored.

If in doubt, quote it\!

**Variables**

To use a variable, simply write the variable name (including the leading dollar sign ($) ) right into the text. The parser will substitute the actual value of the variable into the text. Even if the text is unquoted as allowed above, substitution of variables still takes place.

If you need a dollar sign in the line for real, just make sure it does not come right in front of a word that could make a variable name. If a dollar sign is found with a name that does not exist as a variable, they are both printed out as is.

If two dollar signs occur together and the second forms part of a legal variable name, the variable is substituted as normal and the first dollar sign is left on the line also (since it is not part of the variable name). A single dollar sign by itself will also be left intact.

A variable that represents a date can be formatted by using special identifiers. If you use the control panel then it will take care of all of this for you. But here are the full details about the syntax:

* $DateVariable#SHORTDATE

This will display the $DateVariable using your computers short date format.

* $DateVariable#LONGDATE

This will display the $DateVariable using your computers long date format.

* $DateVariable#CUSTOMDATE\[*format\_string*\]

This will display the $DateVariable using your specified format string.

| Note that you can include the above syntax along with other variables and text. Thus, the following are examples of valid text or field names: |  |
| --- | --- |
| "\&speech" | Will just display a **"** - speech mark |
| "\&speechThis is quoted text\&speech" | Will display **"This is quoted text"**. |
| "This is quoted text with a $Variable embedded in it." | The value of **$Variable** will be put in instead |
| "$Speaker" | Quoted, variable only. |
| $Brother | Unquoted, variable only |
| This allows for much more **flexible** commands. For example: LOOP FROM "Away Talks" WHERE $FieldName IS $FieldValue Hello $Brother. This report was printed on $Today#LONGDATE. |  |


