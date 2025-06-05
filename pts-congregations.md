# Congregations

![Congregations Maintenance Window](<lib/MAP\_DLG\_Congregations.jpg>)

The **Congregations** property page allows you to keep track of the congregations that you exchange speakers with. Each congregation has its own list of speakers to choose from. You can **add**, **delete** or **modify** records.

The window is split into three sections:

* [**Congregations**](<pts-congregations#CONGREGATION\_PANE>)\
The left-hand side is for anything related to each congregation.
* [**Available Speakers**](<pts-congregations#AVAILABLE\_SPEAKERS\_PANE>)\
The right hand side is for anything related to each speaker and the public talks that he gives.
* [**Other Buttons**](<pts-congregations#OTHER\_BUTTONS>)\
Here you can find database records and import / export information.

To learn more about the features of this property page, glance down the table below or highlight the control you are interested in by clicking on the screenshot above.

This property page is one part of the [Maintenance Dialogue](<pts-maintain-databases>). Please click on the link to get an overview of the entire window.

***

## Congregation Information Pane

**Congregations**

Displays a list of congregations that you exchange speakers with. As you select a congregation, the other details get updated automatically.

| ![Congregations context menu](<lib/DLG\_Congregations\_List\_Context\_Menu.jpg>)**Right-click** the list to display this context menu. You can change the **sort order** as indicated. |
| --- |


![Note Icon](<lib/IMG\_Note.png>)The application always defaults to **Sort by Congregation**. Using **Sort by Last Invited** is a handy way of identifying congregations whom you have not done an exchange with.

***

**Congregation Link**

You can associate a **hyperlink** with each congregation. **Right-click** the hyperlink and select **Add Hyperlink** from the context menu. It displays the [Hyperlink Settings ](<pts-congregations-hyperlinks>)window. Click on the link for more details.

The current link is shown in a **tooltip**. If no link has been set the tooltip will display "Congregation Link".

***

**Last Invited**

This shows when you **last** had a speaker from this congregation give a talk in your Kingdom Hall. You can change this date by pressing the arrow or by clicking on the separate parts of the date in the edit box and use the arrow keys to adjust the date.

***

**Meeting Time**

This represents **when** the Public Talk meeting is held for this congregation. You can use the **spin buttons** to alter the hours and minutes or you can enter the values manually. The time is expressed in **24 hour** format.

![Note Icon](<lib/IMG\_Note.png>)Use the [Meeting Time Manager](<pts-time-changes-manager>) if the congregation does not always meet at the same time. The Meeting Time control will be **disabled** if you decide to use the Meeting Time Manager.

***

**Coordinator**

This allows you to specify the **name** of the brother who is assigned as **Talk Coordinator** for the currently selected congregation.

This is a [intelligent edit box](<pts-edit-entries#prompt1>). Click on the link for more details.

***

**New Congregation**

Press this button if you want to add a **new congregation** to the database. It displays the [New Congregation Entry](<pts-congregations-add-new>) window. Click on the link for more details.

You will not be allowed to duplicate an existing congregation.

***

**Modify Congregation**

Press this button if you want to **rename** the currently selected congregation. It displays the [Edit Entry](<pts-edit-entries>) window. Click on the link for more details.

Very occasionally, a congregation might change it's name, hence this function has been provided. You will not be allowed to duplicate an existing congregation already in the list.

![Note Icon](<lib/IMG\_Note.png>)When you do change the name, all of its associated speakers and journal entries get updated automatically.

***

**Delete Congregation**

Press this button if you want to **delete** the currently selected congregation from the database. All associated speakers and journal entries will also get deleted. You are asked to confirm your request since the data will be permanently deleted.

![Note Icon](<lib/IMG\_Note.png>)This button is disabled if the congregation has **future talk assignments** in the database (home or away).

***

**Local Congregation**

Set this option if the selected congregation is **your** local congregation. It is important to **set this option correctly** as it is used to determine where your available Away Speakers are from.

***

**Congregation Notes**

This allows you to add any other notes about the currently selected congregation. When you **hover the mouse** over the edit box it will display the current congregation **memo information** ([click here](<pts-congregations#speakernotes>) for an example).

***

**Memo**

Click this button to display the [Congregation Entry](<pts-congregations-add-new>) window. Here you can alter just the the **note** and **memo** details for the Congregation / Coordinator. Al other controls are disabled.

When you hover the mouse over either of the edit boxes it will display the current memo details ([click here](<pts-congregations#speakernotes>) for an example).

***

**Location Map**

This allows you to select am **image** (BMP, GIF, JPG\|JPG, PNG, TIF\|TIFF) for use in your **custom report scripts**. Only the location of the image is stored and not the actual image itself. Such images can be displayed in custom report scripts using the **IMAGE** command.

Full details about how these images can be used within custom report scripts can be found in [*Script Editor*](<pts-insert-image>) and [Script Syntax](<pts-script-command-syntax#image>).

***

## Available Speakers Pane

**Available Speakers**

Shows a list of speakers for the currently selected congregation that you can exchange with.

| ![Congregation context menu](<lib/DLG\_Home\_Talk\_Entry\_Context\_Menu.jpg>)**Right-click** over the drop-down list to display a small pop-up menu. This will provide you with information about the speaker's **recent talk assignments**. Read more about the Speaker pop-up menu [here](<pts-speaker-context-menu>). |
| --- |


***

**Ministerial Servant**

This indicates if the selected speaker is appointed as a **Ministerial Servant**. Please click [Modify Speaker](<pts-congregations#modspeaker>) to adjust this setting.

***

**Speaker Link**

You can associate a **hyperlink** with each speaker. **Right-click** the hyperlink and select **Add Hyperlink** from the context menu. It displays the [Hyperlink Settings ](<pts-congregations-hyperlinks>)window. Click on the link for more details.

The current link is shown in a **tooltip**. If no link has been set the tooltip will display "Speaker Link".

***

**Talk Numbers**

This shows a list of talk numbers that the currently selected speaker gives. **Favourite** outlines are indicated in a **bold** font in a different colour. This colour is set from the [Preferences](<OptionsTextColours.HTM>) window. It defaults to **red**.

***

**New Speaker**

Press this button if you want to **add** a new speaker to the database for the currently selected congregation. It displays the [Speaker Entry](<pts-edit-entries>) window. Click on the link for more details. You will not be allowed to duplicate an existing speaker already in the list.

***

**Modify Speaker**

Press **Modify Speaker** if you want to modify the currently selected speaker details including his talk numbers. It displays the [Speaker](<pts-new-modify-speaker>) window. Click on the link for more details.

![Note Icon](<lib/IMG\_Note.png>)The **Modify Speaker** button is **disabled** if no speaker is selected.

***

**Delete Speaker**

Press this button if you want to **delete** the currently selected speaker from the database. You are asked to confirm your request since the data will be permanently deleted.

![Note Icon](<lib/IMG\_Note.png>)The **Modify Speaker** button is disabled if the speaker has **future talk assignments** in the database (home or away).

***

**Change Congregation**

| ![Choose Congregation](<lib/DLG\_Congregations\_Change\_Congregation.jpg>)Press this button if you want to **move** the selected speaker to **another** congregation. It displays the **Choose Congregation** window with which you simply select the **target** congregation. All the speaker's talk numbers will get moved automatically. A speaker must be selected for this button to be available. You will not be permitted to duplicate an existing speakers name in the target congregation. |
| --- |


![Note Icon](<lib/IMG\_Note.png>)Once the speaker has been moved, the next available speaker (if any) is automatically selected.

***

**Availability**

This displays the [Speaker Availability](<pts-speaker-availability>) window. This feature allows you to specify when the brother is not available. His name is shown in **red** on the talk assignment dialogues. Click the link for more details.

***

**Speaker Notes**

This hows you any notes about the currently selected speaker. When you **hover the mouse** over the edit box it will display the current speaker **memo information**.

Press the [Modify Speaker](<pts-congregations#MODIFY\_SPEAKER>) button (see above) to change the notes or memo data.

***

## Other Buttons

**Find**

Press the **Find** button if you want to jump to specific records. It invokes the [Find](<pts-find-entries>) window.

This option is disabled if the current entry has been modified and the **Apply Changes** button hasn't been pressed

***

**Find Next**

Pressing this button **continues** the previous search to find the **next** matching record. This button is disabled if the Find button has not already been pressed, or the searching has reached the end of the records.

***

**Import**

This allows you to [*Import*](<pts-congregations-import>) congregation and / or speaker data into the database. There is a separate topic discussing this option. Please click on the link to learn more.

***

**Export**

This allows you to export or [Synchronize](<pts-congregations-sync-data>) congregation and speaker data. Click on the link to read more about the **synchronization process**.

When you press the button you are asked if you only want to export the selected congregation data:

* If you click **Yes** to this message, the application will create a INI file which is designed to be used by another coordinator.
* If you click **No** it will export all congregation data into a **tab-delimited** text file.

![Note Icon](<lib/IMG\_Note.png>)The **Export** button is disabled if there are presently no records in the database table.

***

**Apply Changes**

This button is only enabled when you have made changes to the currently selected record. Press this button to **update** the database.

If you don't press it, and you move to another record or maintenance page, you will be **prompted** to save changes to this record.
