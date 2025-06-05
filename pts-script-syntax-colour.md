# COLOR / COLOUR

## COLOUR *colour\_data*
## COLOR *colour\_data*

***

*colour\_data* is either:

* A named colour
* An HTML-style hexadecimal colour specification of the form **#RRGGBB.**
* Or a colour component specification of the form **r\[%\], g\[%\], b\[%\]**.

The named colour is one of **BLACK**, **DARK\_RED**, **DARK\_GREEN**, **BROWN**, **DARK\_BLUE**, **DARK\_PURPLE**, **DARK\_CYAN**, **DARK\_GREY**, **DARK\_GRAY**, **LIGHT\_GREY**, **LIGHT\_GRAY**, **LIGHT\_RED**, **LIGHT\_GREEN**, **YELLOW**, **LIGHT\_BLUE**, **LIGHT\_PURPLE**, **LIGHT\_CYAN**, **WHITE**, **ORANGE**.

Note that both British and American spellings are acceptable for both the command **and** the colour names.

**HTML Style Specification**

The HTML-style specification consists of three hexadecimal pairs of digits in the range 00 to FF (hex). There *must* be 6 digits as well as the hash symbol. The component specification must include exactly three components separated by commas. The % sign is optional. Each component must be in the range 0 - 100(%). See also the [HIGHLIGHT](<pts-script-syntax-highlight>) and [BANNER](<pts-script-syntax-banner>) commands.

***

**Examples:**

COLOUR LIGHT\_RED\
COLOUR #FF0000\
COLOUR 100%, 0%, 0%
