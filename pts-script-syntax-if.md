# IF

## IF \[NOT\] *where\_clause \[, where\_clause\]*
## END\_IF

***

**END\_IF** marks the end of the set of commands to be executed once if the current row meets the specified criteria.

*where\_clause* is of the form:

* ***field\_data* IS *text\_data***
* ***field\_data* ISNOT *text\_data***
* ***field\_data* CONTAINS *text\_data***
* ***field\_data* STARTSWITH *text\_data***
* ***field\_data* ENDSWITH *text\_data***
* ***field\_data* ISLESS *numeric\_data (or date\_data)***
* ***field\_data* ISLESSOREQUAL *numeric\_data (or date\_data)***
* ***field\_data* ISMORE *numeric\_data (or date\_data)***
* ***field\_data* ISMOREOREQUAL *numeric\_data (or date\_data)***
* ***field\_data* ISMULTIPLEOF *numeric\_data***

*text\_data* is either a piece of literal text (\* see [below](<pts-script-syntax-if#TEXT\_DATA>)) to compare against (normal rules apply, see the [TEXT](<pts-script-command-syntax#text>) command for details), or **field\_data**. CURRENT and the dot are **not** required, as fields are always from the current loop row being examined (i.e., the one in progress before this IF command). Once again normal rules for field names apply (see the [FIELD](<pts-script-command-syntax#field>) command for details).

**NOT** will examine the criteria for a match, and then do the **opposite**. Thus, a typical condition might be:

IF "Brother" ISNOT "J. Samuels"

IF NOT "Talk Number" ISLESS "1000".

![Note Icon](<lib/IMG\_Note.png>)Note that you can **combine** multiple condition clauses by separating with **commas**. All such clauses are applied to the current row to determine if it is acceptable, and if not, the contents of the **IF** are ignored. Any condition clauses that cannot be understood are ignored and no attempt is made to apply them to the current row (but any other clauses on the line are still checked).

![Note Icon](<lib/IMG\_Note.png>)Note also that you can embed inner loops and IFs within existing loops or Ifs, but for Ifs, the row being examined is **always** the current row from the **innermost** LOOP containing the **IF**.

Each **IF** must be matched by an **END\_IF**, and all commands between those two commands will be executed if the current row matches the criteria.

*field\_data* is exactly as for the [FIELD](<pts-script-command-syntax#field>) command.

Unlike commands such as [FONT](<pts-script-syntax-font>), the keywords and parameters for the **IF** command, if supplied, must be supplied in the order shown. Condition clauses obviously can be in any order, though, within their section of the command.

*text\_data*#8202;**\*** The text value can also be a variable name, such as $variable. Also, it is important to use valid text if specifying literal text. Depending on the field type, you must follow this set of rules (not that you don't need to worry if you are creating the script through the editor).

| Text Field | Text fields have no limitations. Virtually any value is accepted. |
| --- | --- |
| Numeric Field | Number fields expect to be numeric. So only use numbers (0 to 9) |
| Tentative Field | Tentative field is actually a **YES/NO** field. Use: 0 for YES 1 for NO |
| Date Field | Date fields must follow a strict pattern: #YYYY MM DD# For example, given the date "January 4th, 1999", it would be represented with: #1999 01 04# |


***

**Example:**

IF "Chairman" IS "Chairman 1"\
&nbsp; &nbsp; (commands go inside IF)\
END\_IF
