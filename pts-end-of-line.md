# End of Line

| ![End of Line button](<lib/DLG\_End\_Of\_Line\_Button.jpg>)Click **End of Line** on the **CONTENT** ribbon panel to insert an End of Line command. Read more: [Command syntax](<pts-script-syntax-eol>) |
| --- |


There are no options for this command. Causes all pieces of text issued since the last **EOL** (or the beginning of the script) to be output in the colours and fonts selected.

Think of it as the Enter Key on one of those electric typewriters, where you input your text and only when you have finished does it commit it to the paper. This is a similar concept.

![Note Icon](<lib/IMG\_Note.png>)If multiple **ALIGN** commands have been issued since the last **EOL** (or script start), only the **latest** issued will be in effect.

You **must** use **EOL** to output text otherwise it will not show in the editor. Note that xxxFIELD and xxxDATE commands are also treated as pieces of text in this way.
