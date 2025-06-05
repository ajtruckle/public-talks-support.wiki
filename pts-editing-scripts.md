# Editing Scripts

| ![Image](<lib/DLG\_Manage\_Custom\_Reports\_Editor\_Button.jpg>)Click **Manage Custom Reports** on the **HOME** ribbon panel to display the Custom Script Editor. Then, to enable the features of the editor you must either: [Create](<pts-manage-custom-reports#NEW>) a new script. [Copy](<pts-manage-custom-reports#COPY>) or [Edit](<pts-manage-custom-reports#EDIT>) an existing script. The **title** of the script file being edited is displayed in the **title bar** of the editor. |
| --- |


![Custom Script Editor Window](<lib/DLG\_Custom\_Script\_Editor.jpg>)

## Overview

The **Custom Script Editor** is provided as a way for you to **create** and **modify** custom report script files. Such files are needed for you to be able to create your own [custom reports](<pts-new-custom-reports>).

![Note Icon](<lib/IMG\_Note.png>)There are three [*tutorials*](<pts-tutorials>) to go along with this help topic. These will help you understand how to write scripts using the editor.

This script editor is **page aware**. You should set the [printer settings](<pts-main-menu>) before using the editor. It will detect if you are using **A4** or **LETTER** paper sizes and what **orientation**. If you select any other paper size, it will default to **A4**. The main thing is to remember to set the **paper size** to A4 or LETTER and the **orientation** **before** invoking the custom script editor. This will ensure that your report displays correctly. It will attempt to use a **margin** of **1cm** all around the page, but this might be larger depending upon your printer's limitations.

You can **maximise** the editor to take up the **full screen**. Doing so will give you the widest possible **raw script** list box to work with. The application will remember whether it was maximized or minimized when last closed, and if neither, remembers its left and top position when last closed. It will come back in this state / position when next opened.

## What is a Custom Report Script file?

It is a special file with the file extension **.CRS** and contains a series of **commands**. These commands determine not only the **look and feel** of the custom report, but also the **information** gets included from the database.

If you can get familiar with the right way of using script files, you should be able to produce virtually **any type** of custom report that you like. Several custom reports are already provided. Please view these reports as well. Using both the samples and the help topics, you shouldn't have too many problems.

***

## Integrated Development Environment

The editor can be logically divided into **five** separate **sections**. You can click on the links to jump straight to the **section** you are interested in.

* **Section 1:** [Ribbon Panels](<pts-editing-scripts#SECTION1\_RIBBON\_PANELS>)
* **Section 2:** [Page Preview](<pts-editing-scripts#SECTION2\_PAGE\_PREVIEW>)
* **Section 3:** [Raw Script Pane](<pts-editing-scripts#SECTION3\_RAW\_SCRIPT\_PANE>)
* **Section 4:** [Context Menu](<pts-editing-scripts#SECTION4\_CONTEXT\_MENU>)
* **Section 5:** [Request Variables Pane](<pts-editing-scripts#SECTION5\_REQUEST\_VARIABLES>)

If you are an advanced user, you may view the [Script Command Syntax](<pts-script-command-syntax>) help topic for further information.

***

## Section 1: Ribbon Panels

**Two** new ribbon panels appear when you are using the editor. These are:

* [CONTENT](<pts-content-ribbon>) ribbon panel
* [SYSTEM](<pts-system-ribbon-panel>) ribbon panel

These panels allows you to add new script commands into the script and update existing ones. Getting familiar with the features of these ribbon panels is advised, as it will save you having to understand the underlying [Script Command Syntax](<pts-script-command-syntax>).

Click on the links to learn more about each of these panels and how they can be used in the editor.

***

## Section 2: Page Preview

| ![Custom Script Editor - Page Preview](<lib/DLG\_Custom\_Script\_Editor\_Page\_Preview.jpg>)The page preview shows you what the created custom report would look like. This screenshot was taken at 1:1 scale and shows part of the **lower area** of the view. It displays **one page** at a time. Move to other pages by using the **page toolbar** which you can see here. As previously mentioned, the page view is based upon the current **printer settings**. It is important to remember that the information that gets displayed here is determined by the [date range](<pts-manage-custom-reports#DATE\_RANGE>) settings that were in place at the time you invoked the script editor. So if you expected information to display, and it doesn't, it is quite possible that the date range was not right. To change it, you must click OK (to save script) and change the dates on the [Custom Reports](<pts-manage-custom-reports>) maintenance page. |
| --- |


***

## Section 3: Raw Script Pane

| ![Custom Script Editor - Raw Script Pane](<lib/DLG\_Custom\_Script\_Editor\_Raw\_Script.jpg>)The **raw script pane** displays the **actual contents** of the custom report script. Commands can be **added**, **modified** or&nbsp; **deleted**. It is these commands that determine the look and feel of the custom report and what information it will display. It uses **syntax highlighting** (colours can be personalised to your taste) to clearly show you what are: [Keywords](<OptionsTextColours.HTM#keywordtext-colour>) [Functions](<OptionsTextColours.HTM#functiontext-colour>) [Variables](<OptionsTextColours.HTM#variabletext-colour>) [Comments](<OptionsTextColours.HTM#scriptcomment>) [Errors](<OptionsTextColours.HTM#scripterror>) Such colour highlighting should aid you in understanding your script and identifying errors (see next section for more information about [*identifying errors*](<pts-editing-scripts#SCRIPT\_ERRORS>)). ![Note Icon](<lib/IMG\_Note.png>)Errors can be minimised by creating and modifying scripts **within the editor**. However they might creep in if you **paste** in a script from another source. Any lines of text in the list box that are not displayed completely (because they are longer than the width of the pane) will display in their entirety as a **tooltip** if you hover the mouse over the line of text. This saves you having to use the horizontal scroll bar to scroll left and right to view the rest of the text. **Adding Commands** To add a new command into the script list box, either use the features of the [ribbon panels](<pts-editing-scripts#SECTION1>) or **paste** the text in from the clipboard (yes, you can create the script file in your own editor and paste it in - but for this to work you must ensure the [Script Command Syntax](<pts-script-command-syntax>) is valid). Place the solid cursor (blue on this screenshot) at the location where you want the new command to be inserted. The next command inserted will push the selected line down, and thus goes **before** that line. **Editing Commands** To modify a command, just **double click** it and make the changes in the control panel. Or **right-click** and select **Edit Line** from the [context menu](<pts-editing-scripts#SECTION4>). **Deleting Command** To delete **one or more** commands from the pane, use standard window selection methods and press the **delete** **key**. Or right-click the selected lines and select **Delete** from the [context menu](<pts-editing-scripts#SECTION4>). **Cancel Changes** Press this button if you want to cancel all the changes you have made and close the script file. **Save Script** Press this button to save the current script to your hard disk drive. | Script Errors When a script has been fully [refreshed](<pts-script-editor-context-menu#REFRESH>), some pieces may render as if there is a **problem** in the script. The problem can fall into one of **three** main categories: An error in the way the script has been written (e.g. an incorrect field name). The use of a variable whose value has not been previously set, or is currently of a type that can't be combined with the rest of the expression (string vs. numeric). The use of a variable whose type is compatible, but its contents are invalid for what it is being used for (e.g. a string variable with an invalid field name, or a numeric variable way outside the length of a string you are trying to manipulate). | ![Example script error](<lib/DLG\_Custom\_Script\_Editor\_Error1.jpg>)If an **\<ERROR\>** ends up on the [page preview](<pts-editing-scripts#SECTION2\_PAGE\_PREVIEW>) , then in the **Raw Script Pane** the **source line** that produced that piece of text will now be **underlined with a red squiggle**, similar to when Word detects a spelling mistake. |
| --- |
 ![Note Icon](<lib/IMG\_Note.png>)Note that since commands within loops can spawn multiple copies of text and some may render correctly and some may not (depending on the state of variables per loop), if **any** rendered text from that command generates an error, the command will be underlined. | ![Script error description](<lib/DLG\_Custom\_Script\_Editor\_Error2.jpg>)If you **right-click** the marked line, the usual [context menu](<pts-editing-scripts#SECTION4>) will appear. You should now see, however, **additional** menu entries marked with a **red exclamation mark** icon on the left. These are how the script engine reports back to you what it encountered, that caused the error. You cannot do anything with these menu entries; they are for information only. At this point you should try to correct the line of script, or add additional script around it to ensure that variables don't go out of range; once the script has re-rendered without problems, the squiggles will go away. |
| --- |
 ![Note Icon](<lib/IMG\_Note.png>)Due to the way script is currently inserted and attempts to re-render only what is necessary for speed, you may need to use **CTRL + F5** to perform a **full refresh** before trying to address any errors. When script is first pasted in it will often result in **false alarms** until fully refreshed. |
| --- |
 |
| --- |


## Section 4: Context Menu

This handy **context menu** gives you access to several **additional features** which you will not find on the Custom Script Editor ribbon panels. Display it by **right-clicking** the [*Raw script*](<pts-editing-scripts#SECTION3>) list area of the editor.

***

## Section 5: Request Variables Pane

| ![Custom Script Editor - Request Variables](<lib/DLG\_Custom\_Script\_Editor\_Request\_Variables.jpg>)The **Request Variables** pane window is self explanatory. It will only be of use to you if you have included one or more [REQUIRES](<pts-request-user>) script commands. If you have **any variables** referenced in your script within the editor, it will show the **Required Variables** window until you have **set all the values**. Also, if you add a **new** **REQUIRES** command to the script, it will do the same. All of the **prompts** that you have assigned to variables are shown in a list. Just select the prompt and then use the edit box or drop-down list to update the information for the variable. |
| --- |


![Note Icon](<lib/IMG\_Note.png>)Note that this panel can be permanently **pinned** so that it is always visible. Just click on the small **pin** at the top right to toggle this feature.

**Update**

Press the **Update** button after you have specified **all variables** to commit the change(s) into the editor.

![Note Icon](<lib/IMG\_Note.png>)Remember that **AwaySpeaker** and **Congregation** are special variables. These will present a drop-down list of data for you to select an appropriate value from. Otherwise you can enter the text directly. In addition, any variable that you supplied **default options** for, will show them in the drop-down list too.

To use the variable in your script, you must place a **$** before the variable name. Several of the sample scripts included use variables. These should give you a good idea on how to use them effectively.

For detailed information about using variables in your script file, look up the script command syntax for the [*TEXT*](<pts-script-syntax-text>) command.
