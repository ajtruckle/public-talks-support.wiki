# LOOP

## LOOP \[FROM\] *table\_data* \[NODATERANGE\]&nbsp;
## &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \[WHERE *where\_clause*\[, *where\_clause*\]\]&nbsp;
## &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \[\[REVERSE\_\]SORTBY *field\_data*\]&nbsp;
## &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \[ROW\_COUNT *$variable\_name*\]
## END\_LOOP

***

*table\_data* is one of the **table names** in the database (if you have added your own tables, you could choose one of them). **END\_LOOP** marks the end of the set of commands to be repeated once for every row pulled from the table (but only those rows that meet the specified criteria).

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

*field\_data* is **always** a field from the new table (the one named in the **LOOP** command). Normal rules for field names apply (see the [FIELD](<pts-script-syntax-field>) command for details).

*text\_data* is either a piece of literal text **(\* see [below**](<pts-script-syntax-loop#TEXT\_DATA>)**)** to compare against (normal rules apply, see the [TEXT](<pts-script-syntax-text>) command for details), or a special form of a field of the form **CURRENT.*field\_data***. CURRENT and the dot are required, and indicate that the data should be compared against a field from the **current row being examined** (i.e., the one in progress before this **LOOP** command). Once again normal rules for field names apply (see the [FIELD](<pts-script-syntax-field>) command for details).&nbsp;

Thus, a typical loop might be:

LOOP FROM "Away Talks" WHERE "Brother" ISNOT "J. Samuels"

or

LOOP FROM "Away Talks" WHERE "Last Given" IS CURRENT."Talk Date"

Note that you can **combine** **multiple** **WHERE** clauses by separating with **commas**. **All** such clauses are applied to the current row to determine if it is acceptable, and if not, the next row is fetched and so on, until none are left. Note that you must be prepared for the possibility that no rows at all match the criteria for a **LOOP** command, and thus it will appear to have no effect.

Any **WHERE** clauses that cannot be understood are ignored and no attempt is made to apply them to the current row (but any other clauses on the line are still checked).

You can embed **inner** loops within existing loops. Each **LOOP** must be matched by an **END\_LOOP**, and all commands between those two commands will be executed for each matching row. However, if an outer loop skips a row because it does not match the criteria, any inner loops will *not* be executed for that row. This is logical - if the row is not suitable for the outer loop, then it is not suitable for **anything** within that loop, including inner loops. Once a loop has ended the table it was examining is no longer 'current', and **FIELD** commands will revert to the **outer** loop (or nothing if there are no outer loops).

You can optionally **sort** the order in which rows are processed from this loop by adding **SORTBY** (increasing order) or **REVERSE\_SORTBY** (decreasing order).&nbsp;

The **NODATERANGE** keyword will prevent the loop from using the date range specified when creating the report (or before entering the editor, if editing the script). Note, though, that the date range **only** applies to **Away Talks**, **Congregations**, **Home Talks**, **Public Talk Titles** tables - it has no effect on any other table, even ones you may have added. It will be ignored for any other table.

You can optionally **save** the **number of rows** in the loop to a **user defined variable** by adding **ROW\_COUNT "$variable-name"** to the end of the **LOOP** command. The variable needs to be already defined at the top of the script using [*REQUIRES*](<pts-request-user>). Be careful not to use this row count variable for any other part of the loop command, such as **WHERE** or **SORTBY** clauses, otherwise you won’t get the expected results.

Unlike commands such as **FONT**, the keywords and parameters for the **LOOP** command, if supplied, must be supplied in the order shown. **WHERE** clauses obviously can be in any order, though, within their section of the command.

*text\_data*#8202;**\*** The text value can also be a variable name, such as $variable. Also, it is important to use valid text if specifying literal text. Depending on the field type, you must follow this set of rules (not that you don't need to worry if you are creating the script through the editor).

| Text Field | Text fields have no limitations. Virtually any value is accepted. |
| --- | --- |
| Numeric Field | Number fields expect to be numeric. So only use numbers (0 to 9) |
| Tentative Field | Tentative field is actually a **YES/NO** field. Use: 0 for YES 1 for NO |
| Date Field | Date fields must follow a strict pattern: #YYYY MM DD# For example, given the date "January 4th, 1999", it would be represented with: #1999 01 04# |


***

**Examples:**

(Statement split over multiple physical lines for clarity only)

LOOP FROM "Home Talks" WHERE "Chairman" IS "Chairman 1" SORTBY "Last Given"\
&nbsp; &nbsp; (commands go inside loop)\
END\_LOOP\
\
REQUIRES "Number Home Talks (internal variable)" AS $HomeTalksRowCount VALUES "0"\
LOOP FROM "Home Talks" WHERE "Chairman" IS "Chairman 1" \
&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; SORTBY "Last Given" ROW\_COUNT "$HomeTalksRowCount"\
&nbsp; &nbsp; (commands go inside loop)\
END\_LOOP\
TEXT "Number of rows found: $HomeTalksRowCount"\
EOL
