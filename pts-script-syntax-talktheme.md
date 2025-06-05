# TALK_THEME

## TALK\_THEME *talk\_data*

***

*talk\_data* is either a number representing a talk number to translate directly, or it is the name of a field in the current row (normal rules apply, see the [FIELD](<pts-script-syntax-field>) command for details).

The contents of the field, once extracted, are treated as the talk number and the scripting parser attempts to translate them. If the translation fails, the data supplied as a parameter (or read from the database) is simply shown instead.

***

**Examples:**

TALK\_THEME "Talk Number"\
TALK\_THEME 122
