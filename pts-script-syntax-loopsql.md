# LOOP SQL

## LOOP SQL "*full\_sql\_select\_statement*" \[ROW\_COUNT $*variable\_name*\]

## (commands go inside LOOP)

## END\_LOOP

***

*full\_sql\_select\_statement* should be a complete **SQL SELECT** statement to gather the records that you require; it will be passed almost verbatim to the database drivers. Like the data for the [TEXT](<pts-script-syntax-text>) command it can contain **embedded variables**, which will be translated before passing through.

![Note Icon](<lib/IMG\_Note.png>)Unlike standard **WHERE** clauses it cannot contain **CURRENT."field\_name"**. If you need this then you should use[ VARIABLE\_FIELD](<pts-script-syntax-field#VARIABLE\_FIELD>) to assign the field to a variable, and embed the variable instead.

Since SQL requires **single quotes** around strings, if you are embedding variables in the string, they must still be surrounded in the single quotes – this is not done automatically. This allows a numeric variable to be entered and still form legal SQL.

Since a **SELECT** statement can contain **table joins**, this can be used to simplify and speed up scripts by combining what would originally have been nested loops into a single action. However, unlike in most implementations of SQL, if two tables have a field of the same name, these cannot be accessed separately within your script. This is because fields are only accessed by the field name, with no table to qualify it. To overcome this you should us SQL’s **AS** keyword to create an **alias** for the field name. This will then provide a unique name that can be used to extract the field.

**NODATERANGE** and **SORTBY** / **REVERSE\_SORTBY** are **not supported** when using raw SQL syntax. Doing so will confuse the parser and will most likely result in failure. **ROW\_COUNT** is still supported as normal.

***

**Examples:**

(Statement split over multiple physical lines for clarity only)

LOOP SQL “SELECT \* FROM \[Away Talks\] \
&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; WHERE \[Brother\] \
&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; LIKE ‘$strThisBrother’ \
&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ORDER BY \[Talk Date\];” ROW\_COUNT $iNumRows\
&nbsp; &nbsp; ...\
END\_LOOP\
\
LOOP SQL "SELECT \[Congregation Speakers\].Speaker, \
&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \[Congregation Speakers\].Notes, \
&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Congregations.Notes AS \[CongNotes\]\
&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; FROM \[Congregation Speakers\]\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; INNER JOIN Congregations\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ON \[Congregation Speakers\].Congregation = Congregations.Congregations"\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ORDER BY \[Congregation Speakers\].Speaker"\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ROW\_COUNT $iNumRows\
&nbsp; &nbsp; FIELD "Notes" (the speaker notes)\
&nbsp; &nbsp; EOL\
&nbsp; &nbsp; FIELD "CongNotes" (was the congregation Notes field, now aliased)\
&nbsp; &nbsp; EOL\
END\_LOOP
