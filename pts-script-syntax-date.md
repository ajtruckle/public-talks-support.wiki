# DATE

## SHORTDATE
## SHORTDATE\_TODAY
## LONGDATE
## LONGDATE\_TODAY
## CUSTOMDATE *format\_string*
## CUSTOMDATE\_TODAY *format\_string*

***

**SHORTDATE** and **LONGDATE** have no parameters. These insert today's date in the current format specified by Control Panel on your computer. The command versions ending with **\_TODAY** are exactly the same.

The **CUSTOMDATE** requires a *format\_string.* This determines how the date will be displayed in the report. Please see the [custom date format string](<pts-custom-date-format-string>) help topic for details of this.

If you want to use the **date range** **dates** that you might have passed in to the editor, then you can use the following commands, which behave exactly the same, except they use the start and end range dates:

**SHORTDATE\_STARTDATE**\
**LONGDATE\_STARTDATE**\
**CUSTOMDATE\_STARTDATE *format\_string***\
**SHORTDATE\_ENDDATE**\
**LONGDATE\_ENDDATE**\
**CUSTOMDATE\_ENDDATE *format\_string***

If you use these start and end range dates, and you haven't actually set a date range (because you checked the "All Entries" option) it will say "\<No date range specified\>" in the report.

***

**Examples:**

SHORTDATE\
LONGDATE\
CUSTOMDATE "%A, %d %b, %Y"
