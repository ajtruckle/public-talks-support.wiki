# FIELD

## FIELD *field\_data*
## SHORTDATE\_FIELD *field\_data*
## LONGDATE\_FIELD *field\_data*
## CUSTOMDATE\_FIELD *field\_data format\_string*
## TIME\_FIELD *field\_data*
## VARIABLE\_FIELD *field\_data variable\_data\[#format\_string\]*

***

*field\_data* is a piece of text interpreted in exactly the same way as for a **TEXT** command (see the [TEXT](<pts-script-syntax-text>) command, and the section [Literal Text, Variables \& Quotes](<pts-script-command-syntax#LITERAL\_TEXT\_VARIABLES\_QUOTES>)). The difference is that the resulting piece of text must represent a valid field in the current database row. If it does not, "\<ERROR\>" is shown. If there is no loop currently in effect, and thus no current database row, then it also shows as "\<ERROR\>".

**SHORTDATE\_FIELD** and **LONGDATE\_FIELD** work the same as **FIELD**, but in addition they interpret the text retrieved as a date in your PC's short or long date format.

**CUSTOMDATE\_FIELD** additionally requires a *format\_string.* This determines how the date will be displayed in the report. Please see the [custom date format string](<pts-custom-date-format-string>) help topic for details of this. If you just use **FIELD** to pull out a date field from the database, it will be shown in the database's natural format.

![Note Icon](<lib/IMG\_Note.png>)The field name supplied for **CUSTOMDATE\_FIELD** -must- be in **speech marks**, as must the format string. This is in contrast to the field name as specified for the other **FIELD** commands, which **does not** need to be in speech marks. If you fail to put the speech marks, the parser will not understand and the output will be undefined.

**TIME\_FIELD** works the same as **FIELD**, but in addition it interprets the text retrieved as a time using the format specified in the application [General](<pts-preferences#TIMES\_CUSTOM\_FORMAT>) preferences. This will either be **12 hour** (the default) or a **custom format**. You should only use this script command for fields that hold the meeting time as a text string.

**VARIABLE\_FIELD** assigns the value of the field to an existing variable. Thus the variable value will change with each iteration of the [LOOP](<pts-script-syntax-loop>). However it does mean that you can now use any given field value elsewhere in your report.

All variables must be already declared using the [*REQUIRES*](<pts-script-syntax-requires>) command. You can add a hash **#** after the variable name with a format string to get the parser to fill the variable in a certain way. Here are the possible alternatives:

| $VariableName | This will save the contents of the variable in it's raw state with no additional formatting. |
| --- | --- |
| $VariableName#**TIME** | This will format the variable value as a "Time" field, taking into account application [General](<pts-preferences#TIMES\_CUSTOM\_FORMAT>) preferences. |
| $VariableName#**TALK\_THEME** | This will format the variable value as a "Talk Theme". You should use this with "Talk Number" fields. |
| $VariableName#**SHORTDATE** | This will format the variable value as a short date. |
| $VariableValue#**LONGDATE** | This will format the variable as a long date. |
| $VariableName#**CUSTOMDATE\[format\_string\]** | This will format the variable using your specified format string. Please see the [custom date format string](<pts-custom-date-format-string>) help topic for details of this. |
| $VariableName#**COUNT** | This will format the variable with the count of characters in the field if it is of **string** type, or '-1'. ![Note Icon](<lib/IMG\_Note.png>)Note that for **integer** field types, if used this will produce the count of characters in the **number**. |
| $VariableName#**TTCOUNT** | This will format the variable with the count of characters in the field after interpreting it as a **talk theme title**. ![Note Icon](<lib/IMG\_Note.png>)Note that since **#TALK\_THEME** is normally used to format a talk number into a talk theme title, **#TTCOUNT** replaces **#COUNT** for talk numbers to correctly get the count of characters in the title. |


**Examples:**

FIELD "Chairman"\
SHORTDATE\_FIELD "Last Given"\
LONGDATE\_FIELD "Last Given"\
CUSTOMDATE\_FIELD "Last Given" "%B %y"\
TIME\_FIELD "Time"\
\
VARIABLE\_FIELD "$RowNumber" "$NumberOfHomeTalks"\
VARIABLE\_FIELD "Speaker" "$VisitingSpeaker"\
VARIABLE\_FIELD "Last Given" "$varLastGiven#LONGDATE"
