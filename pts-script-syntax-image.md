# IMAGE

## IMAGE *scale\_factor% image\_data*
## IMAGE *field\_data*

***

*scale\_factor%* specifies the size of the image. The default is 100% when this setting is missing.

*image\_data* represents the full path spec to an image held on your computer. Images must be in BMP, GIF, JPG\|JPEG, PNG or TIF\|TIFF file format. The image will be aligned using the current font [alignment](<pts-script-command-syntax#align>) setting.

*field\_data* is a piece of text interpreted in exactly the same way as for a **TEXT** command (see the [TEXT](<pts-script-syntax-text>) command, and the section [*Literal Text, Variables \& Quotes*](<pts-script-command-syntax#LITERAL\_TEXT\_VARIABLES\_QUOTES>)). The difference is that the resulting piece of text must represent a valid field in the current database row. If it does not, a small ![Image](<lib/IMG\_CRS\_Syntax\_Missing.gif>) is shown. The **IMAGE** command should only be used in this context inside a [LOOP](<pts-script-syntax-loop>).

***

**Examples:**

IMAGE 100% "F:\\My Documents\\Public Talks\\HallMap.jpg"\
IMAGE 100% "CURRENT.Location Map"
