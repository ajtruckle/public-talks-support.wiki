# Raw SQL Loop

| ![Raw SQL button](<lib/DLG\_Raw\_SQL\_Button.jpg>)Click **Use raw SQL for the loop** on the **Insert DB Loop** window to display the Raw SQL window. Read more: [Command Syntax](<pts-script-syntax-loopsql>) |
| --- |


![Raw SQL Window](<lib/DLG\_Raw\_SQL.jpg>)

This window allows you to perform more complex **database queries**. You can design your query using [Microsoft Access](<pts-database-loop-rawsql#USING\_MICROSOFT\_ACCESS>) if you prefer and then transfer it into the editor. The above query using multiple sorting on the record set.

![Note Icon](<lib/IMG\_Note.png>)It is assumed that you are already familiar with writing SQL queries and you use this facility at **your own risk**.

You must press **Insert** (or **Update** if editing an existing command) for your changes to be applied to the current script in the editor.

***

You can still [save the row count to a variable](<pts-database-loop#row-count>), just like you can on regular [loops](<pts-database-loop#SAVE\_ROW\_COUNT>).

Since we're using raw SQL, **standard SQL rules** must apply:

* **Literal text** and variables designed to hold such data (except dates)\
\= Single quotes
* **Literal dates** and variables designed to hold dates\
\= No delimiter (assumes date has been **SQL formatted** - if not, requires a hash each end)
* **Literal numbers** (floating, integer or true / false) and variables designed to hold such data\
\= No delimiter
* Expression function parameters\
\= Double quotes (our functions require double quotes around strings, and also around dates (even if SQL formatted)).

**Notes:**

* You must specify the sort order yourself within the SQL query (if required).
* You can use variables within your query.

![Note Icon](<lib/IMG\_Note.png>)Don't forget to wrap them with '&nbsp; &nbsp; ' if they relate to a textual comparison (e.g.: '$LocalCong').

* You use CURRENT."Field name" within your query.
* You must **not duplicate** field names when performing table **JOIN's**. Use the **SQL ALIAS** command to ensure that each field in your resulting query is unique.

***

## Using Microsoft Access

What you can do is design your SQL query from inside Microsoft Access. For example, the query shown above looks like this in Microsoft Access:

![SQL Query - Design - In Microsoft Access](<lib/DLG\_Access\_SQL\_Design.jpg>)

Once you have designed your query you can the SQL View in Microsoft Access to see what the query looks like:

![Image](<lib/DLG\_Access\_SQL\_Design\_View.jpg>)

You can then take this query and adapt it to correct syntax for the Custom Script Editor.
