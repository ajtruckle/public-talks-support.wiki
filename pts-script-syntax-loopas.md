# LOOP AS

## LOOP AS *$variable\_name* FROM *start\_expression* \| *options\_list*
## &nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \[TO *end\_expression*\]
## &nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \[INCREMENT *increment\_expression*\] \[ROW\_COUNT *$variable\_name*\]

***

There are **three** types of option / counter loop:

1. ## Literal Options List

LOOP AS *$variable\_name* FROM "*option 1, option 2, option 3*" \[ROW\_COUNT *$variable\_name*\]\
END\_LOOP

2. ## Options List from Variable

LOOP AS *$variable\_name* FROM *$options\_variable\_name* \[ROW\_COUNT *$variable\_name*\]\
END\_LOOP

3. ## Counter Loop

LOOP AS *$variable\_name* FROM *start\_expression* TO *end\_expression*\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \[INCREMENT *increment\_expression*\] \
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \[ROW\_COUNT *$variable\_name*\]\
END\_LOOP

***

**Examples:**

LOOP AS $iLoopCounter FROM 1 TO 10 ROW\_COUNT $iLoopCount\
&nbsp; &nbsp; (commands go inside LOOP)\
END\_LOOP

\
LOOP AS $iLoopCounter FROM "Option 1,Option 2,Option 3" ROW\_COUNT $iLoopCount\
&nbsp; &nbsp; (commands go inside LOOP)\
END\_LOOP

\
$aryStrOptions = "Option 1,Option 2,Option 3"\
LOOP AS $iLoopCounter FROM $aryStrOptions ROW\_COUNT $iLoopCount\
&nbsp; &nbsp; (commands go inside LOOP)\
END\_LOOP
