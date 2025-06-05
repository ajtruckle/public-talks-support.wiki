# EOL

## EOL

***

This command (short for **End Of Line**) has no parameters. Causes all pieces of text issued since the last EOL (or the beginning of the script) to be output in the colours and fonts selected.

Note that if multiple [ALIGN](<pts-script-syntax-align>) commands have been issued since the last EOL (or script start), only the **latest** issued will be in effect. You **must** use EOL to output text, it will not show otherwise.

Note that **xxxFIELD** and **xxxDATE** commands are also treated as pieces of text in this way.

***

**Example:**

EOL
