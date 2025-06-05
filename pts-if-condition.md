# If Condition

| ![IF Condition button](<lib/DLG\_IF\_ConditionButton.jpg>)Click **If Condition** on the **SYSTEM** ribbon panel to display the If Condition window. Read more: [Command Syntax](<pts-script-syntax-if>) |
| --- |


![IF Condition Window](<lib/MAP\_DLG\_IF\_Condition.jpg>)

It is recommended that you read this topic through in it's entirety (and optionally the **IF [***script syntax*](<pts-script-syntax-if>) topic). If you study this topic, along with the sample script provided, you should be well on your way in using this command. Should you still find that you are in deep waters without a paddle, then don't fret\! There is a dedicated area of the support forum for custom report [scripting issues](<http://www.publictalksoftware.co.uk/forum/viewforum.php?f=8>).

![Note Icon](<lib/IMG\_Note.png>)Please note that the **RowNumber** field is shared among all loops at this time. If you have nested loops, **RowNumber** will be correct for the outside loop **before** the nested loop, but not afterwards; it will change to be correct for the nested loop, and thus corrupt the outside version. To work around this, if you need the row number after the nested loop then simply use **VARIABLE\_FIELD** to save it to a variable that you can use later.

To learn more about the features of this window, glance down the table below or highlight the control you are interested in by clicking on the screenshot above.

***

## What is an IF Condition?

For those of you who are not familiar with the concept of **IF** then here follows my attempt at teaching you\! It allows you to introduce **conditional processing** in your scripts. For example:

| ![Sample use of IF command](<lib/DLG\_IF\_Condition\_Sample1.gif>)Here, we have placed all the script commands related to the **Chairman** inside an **IF** condition. This way, the chairman value (and "Chairman:" text) will **only display** on the report **if** there is **anything** to display. This will happen at certain times during the theocratic year, for example, when assemblies and conventions are held. The uses of the **IF** command are **virtually endless** and it is up to you to determine how best to use the features provided. I have attempted to show you a variety of examples in a new **sample script** which you should find installed with the application. ![Note Icon](<lib/IMG\_Note.png>)Please read the help topic about [*using sample scripts*](<pts-tutorial1-script-editor#INSTALLING\_SCRIPTS>) if required. |
| --- |


***

**Negate the result (true \<---\> false)**

This option may require some explaining. It introduces the keyword **NOT** at the start of the criteria. Let me try and explain with an example:

| ![Sample IF command](<lib/DLG\_IF\_Condition\_Sample2.gif>) This **IF** command would cause all subsequent details to display in **red** if the **talk number** was **1000**. | ![Sample IF command (negate)](<lib/DLG\_IF\_Condition\_Sample3.gif>) Here, we used the **negate** setting. This time, subsequent details are shown in **red** if the talk number **is not** 1000. |
| --- | --- |


Usually you would use this facility as some kind of **else** clause in your scripting. Thus you don't have to make two IF commands, each equal but with logically opposite criteria. For example, the example with the Negate option set as illustrated is logically equivalent to an IF statement with the Negate option clear and with the condition “Talk Number” ISNOT “1000”. The Negate option is particularly useful if you have several criteria and you want to ensure the exact logically opposite set of criteria. OK, that was as clear as mud wasn't it\!

***

**Narrowing criteria**

Here you will see listed all of your chosen **criteria parameters**. You can have more than one set of criteria. However you should understand that when you do use more than one set of criteria, that **all criteria** must be satisfied for the IF command to be considered true.

The criteria facility works in a similar way to that used for the**LOOP** command. See the [Editing Criteria](<pts-database-loop-criteria>) help topic.

***

**Grouping criteria**

The criteria facility works in a similar way to that used for the**LOOP** command. See the [Grouping Criteria](<pts-database-loop-criteria-group>) help topics.
