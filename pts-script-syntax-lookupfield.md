# LOOKUP_FIELD

## LOOKUP\_FIELD *"field\_name" $variable\_name* FROM / SQL *normal\_loop\_clause\_syntax*

***

**LOOKUP\_FIELD** combines a normal **LOOP** with an embedded **VARIABLE\_FIELD** command, to extract a single piece of data from a single row of the database.

If multiple rows are returned by the loop command portion, each successive row will overwrite the variable with the data from the relevant field. While this may seem odd, it does have its uses; by listing rows in date order, for example, you can find out data for the last talk heard (for a brother, a talk number, etc.).

*normal\_loop\_clause\_syntax* refers to a normal WHERE clause (FROM) or a proper SQL statement (SQL). See the [*LOOP*](<pts-script-syntax-loop>) topic for more information.

Note that the front half is the same syntax as [*VARIABLE\_FIELD*](<pts-script-syntax-field>).

***

**Example:**

(Statement split over multiple physical lines for clarity only)

LOOP FROM "Home Talks" SORTBY "Last Given"\
&nbsp; &nbsp; LOOKUP\_FIELD "Coordinator" $strCoordinator \
&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; FROM "Congregations" NODATERANGE \
&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; WHERE "Congregations" IS CURRENT."Congregation"\
&nbsp; &nbsp; TEXT "$strCoordinator"\
&nbsp; &nbsp; EOL\
END\_LOOP
