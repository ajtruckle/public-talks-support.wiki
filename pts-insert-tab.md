# Insert Tab

| ![Insert Tab button](<lib/DLG\_Insert\_Tab\_Button.jpg>)Click **Insert Tab** on the **CONTENT** ribbon panel to display the Insert Tab window. Read more: Use tab position [(Command Syntax)](<pts-script-syntax-tab>) Set tab size [(Command Syntax)](<pts-script-syntax-tabset>) |
| --- |


![Insert Tab Window](<lib/MAP\_DLG\_Insert\_Tab.jpg>)

**Tabs** allow the next piece of text to be indented, and more importantly, aligned to a common column within the output.

There are **two** ways of using this window:

* [Use tab position](<pts-insert-tab#USE\_TAB\_POSITION>)\
Use this option when you want to insert a tab into the report at a given position.
* [Set tab size](<pts-insert-tab#SET\_TAB\_SIZE>)\
Use this option to setup how many tab stops you have on each line.

You must press **Insert** (or **Update** if editing an existing command) for your changes to be applied to the current script in the editor.

To learn more about the features of this window, glance down the table below or highlight the control you are interested in by clicking on the screenshot above.

***

* ## Use tab position

**Number of tabs**

You can choose a simple value using either the slider or by typing in the number.

![Note Icon](<lib/IMG\_Note.png>)There may be a **small delay** if you **type in** a number before the slider updates to the same position.

***

**Position**

You can set the position of the tab to:

* **Absolute**\
Absolute column number from the left of the drawing area.
* **Relative**\
Relative tabs from the current position. Relative tabs are useful when you simply need spacing rather than alignment.

***

**Alignment**

Tabs can be set to align on the:

* **Left**
* **Centre**
* **Right**

***

**Use Expression**

You can also use [expressions](<pts-expression-editor>) to calculate a value. If, for example, you were trying to break up rows of data into three columns, you might use an expression such as:

&#52; + ( ($iRowNumber % 3) \* 12)

The above would ensure that the data from consecutive rows tabs across appropriately to each column.

***

* ## Set tab size

You can also change the **tab size** from here and it stays in effect until to change it again or reset it to default.

There are **four** ways to specify the new tab size:

* **Default (5mm)**\
Puts the tabs back to the default of **5 mm** (38 tab stops in portrait, 56 in landscape).
* **Set to number of tab stops**\
Puts the tabs as close as possible to **nn** tabs (you will always get **at-least** that many).
* **Set to % of drawable width**\
Puts the tabs to **nn%** of the entire width between margins (as close as it can get).
* **Set to mm**\
Puts the tabs to **nn millimetres** (as close as it can get).

***

**Value**

Type in the number of tabs you would like to use.value that you would like to use. This option is disabled when **Default (5 mm)** is selected.

***

## Default Tab Indicators

The sample page view shows **vertical lines** indicating all the available **default** tab stops:

![Image](<lib/DLG\_Insert\_Tab\_Indicators.jpg>)

Use these to aid you in determining where an item of text should be placed. Simply **hover** the mouse over a **tab stop** and the **tab stop number** will be displayed in the **status bar**.

![Note Icon](<lib/IMG\_Note.png>)Note that when using the editor, the editor will always show feint lines for the **default** tab stops. Currently it is not possible to show the tab lines per row of text - this may change in the future. Any rendered text, however, **will** show the correct alignment based on the current tab settings.
