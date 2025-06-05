# Revision History

![New version icon](<lib/IMG\_NewVersion.png>)**23.0.4 - 2023 Edition (4th June 2025)**

* &nbsp;
  * **&nbsp; Update** &nbsp; Updated security tokens.
  * **&nbsp; Bug** &nbsp; Corrected Google Calendar sync.

***

![New version icon](<lib/IMG\_NewVersion.png>)**23.0.3 - 2023 Edition (25th October 2023)**

* &nbsp;
  * **&nbsp; Bug** &nbsp; Corrected all **Online Help** hyperlinks. They got broken when I changed to a new domain host.

***

![New version icon](<lib/IMG\_NewVersion.png>)**23.0.2 - 2023 Edition (17th February 2023)**

* &nbsp;
  * **&nbsp; Update** &nbsp; You can now [add](<pts-editing-away-talk-entries#ADD\_TALK\_TO\_LIST>) the **selected talk number** the current speaker's list of talks on the **Away Talk Entry** window.
  * **&nbsp; Update** &nbsp; You can now subscribe to the [Newsletter](<pts-help-menu#NEWSLETTER>) from the main application **Help** ribbon.
  * **&nbsp; Update** &nbsp; You can now write and submit a [User Review](<pts-help-menu#WRITE\_REVIEW>) from the main application **Help** ribbon.
  * **&nbsp; Update** &nbsp; Added [AnyDesk](<pts-help-menu#ANYDESK>) to the **Help** ribbon.
  * **&nbsp; Update** &nbsp; **Windows 7** **(Service Pack 1)** is no longer supported.
- &nbsp;

  - **&nbsp; Update** &nbsp; **Windows 8.1** is no longer supported.

***

![New version icon](<lib/IMG\_NewVersion.png>)**23.0.1 - 2023 Edition (31st January 2023)**

* &nbsp;
  * **&nbsp; Bug** &nbsp; Fixed an issue with the [New / Modify Speaker](<pts-new-modify-speaker>) window showing an **MFC Internal Error** message.

***

![New version icon](<lib/IMG\_NewVersion.png>)**23.0.0 - 2023 Edition (26th January 2023)**

* &nbsp;
  * **&nbsp; Update** &nbsp; The [New / Modify Speaker](<pts-new-modify-speaker#EXCLUDED\_TALK\_OUTLINES>) has been revised to include a list of the public talk outlines that er classified as [Excluded](<pts-add-modify-talks#EXCLUDE\_PUBLIC\_TALK>).
  * **&nbsp; Update** &nbsp; Added **Notes** field to the **Public Talk Titles** database table. Manage the [Notes](<pts-add-modify-talks#NOTES>) field using the **Add** / **Modify Public Talk** window. You can use this field to make notes about any particular outline.
  * **&nbsp; Bug** &nbsp; Fixed issued with displaying [Away / Home Talks](<pts-away-home-talks>) maintenance window and **Invalid Cursor State** error message.

***

![New version icon](<lib/IMG\_NewVersion.png>)**22.0.4 - 2022 Edition (17th September 2022)**

* &nbsp;
  * **&nbsp; Bug** &nbsp; Fixed bug with installer.
  * **&nbsp; Bug** &nbsp; Fixed bug with Twi database.
  * **&nbsp; Bug** &nbsp; Added missing Japanese default labels.

***

![New version icon](<lib/IMG\_NewVersion.png>)**22.0.3 - 2022 Edition (7th June 2022)**

* &nbsp;
  * **&nbsp; Bug** &nbsp; It was not possible to [compact](<pts-compact-database>) a database that was not password protected.
  * **&nbsp; Bug** &nbsp; Other minor bug fixes.

***

![New version icon](<lib/IMG\_NewVersion.png>)**22.0.2 - 2022 Edition (6th June 2022)**

* &nbsp;
  * **&nbsp; Bug** &nbsp; Corrected the Installer. It was not registering the PTSTools DLL library correctly. This was preventing the software from starting.

***

![New version icon](<lib/IMG\_NewVersion.png>)**22.0.1 - 2022 Edition (2nd June 2022)**

* &nbsp;
  * **&nbsp; Update** &nbsp; All dependencies on the various **DatabaseUtility** tool (console application) executables have now been removed. The [Compact](<pts-compact-database>), [Convert](<pts-convert-database>), and [Database Security](<pts-database-security>) (Add / Edit / Remove Password) features are now managed by the **PTS Tools Library**.
  * **&nbsp; Update** &nbsp; The [Select Database](<pts-select-database>) window functionality has been removed for the time being. I felt that it was not really needed any more. But, I have not removed it from the help system just yet, just in-case we decide to reinstate the feature.

***

![New version icon](<lib/IMG\_NewVersion.png>)**22.0.0 - 2022 Edition (4th May 2022)**

* &nbsp;
  * **&nbsp; Bug** &nbsp; Fixed bug with the [Custom Report Script Editor](<pts-editing-scripts#SECTION3\_RAW\_SCRIPT\_PANE>). The [Insert Field](<pts-insert-field>) command would list the wrong fields in the drop-down list if it was preceded by a [Lookup Field](<pts-lookup-field>) command.

***

![New version icon](<lib/IMG\_NewVersion.png>)**21.0.1 - 2021 Edition (31st July 2021)**

* &nbsp;
  * **&nbsp; Update** &nbsp; The minimum supported **Microsoft Access Runtime** is now version 2013. According to the [official documentation](<https://docs.microsoft.com/en-us/office/troubleshoot/access/cannot-use-odbc-or-oledb> "target=\"\_blank\"") it states:

> The [Microsoft Access Database Engine 2016 Redistributable](<https://www.microsoft.com/download/details.aspx?id=54920>) is not provided as a recommended solution for the indicated scenarios as both the Access Database Engine 2016 and M365 Apps use the same major version identifier (16.0) which may introduce unexpected behaviors. Office side-by-side detection will also prevent the installation from proceeding if this scenario is detected.

> The [Microsoft Access Database Engine 2010 Redistributable](<https://www.microsoft.com/download/details.aspx?id=13255>) is no longer suggested as a recommended solution because Office 2010 has reached the end of the Microsoft Support Lifecycle.

***

![New version icon](<lib/IMG\_NewVersion.png>)**21.0.0 - 2021 Edition (15th July 2021)**

* &nbsp;
  * **&nbsp; Bug** &nbsp; Corrected the Installer. It was unable to install downloaded Help Documentation.

***

![New version icon](<lib/IMG\_NewVersion.png>)**20.0.6 - 2020 Edition (7th October 2020)**

* &nbsp;
  * **&nbsp; Bug** &nbsp; Wrong address for Local Talks in PTS (Support Forum: [Discussion](<https://www.publictalksoftware.co.uk/support-forums/topic/wrong-address-for-local-talks-in-pts/> "target=\"\_blank\""))

***

![New version icon](<lib/IMG\_NewVersion.png>)**20.0.5 - 2020 Edition (25th July 2020)**

* &nbsp;
  * **&nbsp; Update** &nbsp; Added **Miscellaneous #2** and **Miscellaneous #3** to the [Home Talk](<pts-editing-home-talk-entries#ASSIGNMENTS>) window.
  * **&nbsp; Update** &nbsp; You can default the **Miscellaneous #2** and **Miscellaneous #3** assignments to **\<NONE\>** on the [Preferences](<pts-preferences#DEFAULT\_TO\_NONE>) window.
  * **&nbsp; Update** &nbsp; You can can adjust the position of the **Miscellaneous #2** and **Miscellaneous #3** labels on the [Summary Info](<pts-summary-info>) panel.
  * **&nbsp; Update** &nbsp; Added **Miscellaneous #2** and **Miscellaneous #3** to the [Summary Info](<pts-away-home-talks#SUMMARY>) panel on **Home / Away Talks** maintenance window.
  * **&nbsp; Update** &nbsp; You can now [Import / Export](<pts-away-home-talks-import>) the **Miscellaneous #2** and **Miscellaneous #3** assignments on the **Home / Away Talks** maintenance window.
  * **&nbsp; Update** &nbsp; You can now [Import / Export](<pts-brothers-import>) the **Miscellaneous #2** and **Miscellaneous #3** assignments on the **Brothers** maintenance window.

***

![New version icon](<lib/IMG\_NewVersion.png>)**20.0.4 - 2020 Edition (21st July 2020)**

* &nbsp;
  * **&nbsp; Bug** &nbsp; Co-Host problem still on PT (Support Forum: [Discussion](<https://www.publictalksoftware.co.uk/support-forums/topic/co-host-problem-still-on-pt/> "target=\"\_blank\""))

***

![New version icon](<lib/IMG\_NewVersion.png>)**20.0.3 - 2020 Edition (3rd May 2020)**

* &nbsp;
  * **&nbsp; Update** &nbsp; The **Host** and **Co-host** assignments are now included when synchronizing with your [Google Calendar](<pts-google-calendar>).
  * **&nbsp; Update** &nbsp; The **Host** and **Co-host** assignments are now included when using the [Rearrange Dates](<pts-rearrange-dates#PAGE3B>) wizard.
  * **&nbsp; Update** &nbsp; You can default the **Host** and **Co-host** assignments to **\<NONE\>** on the [Preferences](<pts-preferences#DEFAULT\_TO\_NONE>) window.
  * **&nbsp; Update** &nbsp; You can assign the **Host** and **Co-host** using the [Assignments Editor](<pts-assignments>).
  * **&nbsp; Update** &nbsp; You can can adjust the position of the **Host** and **Co-host** labels on the [Summary Info](<pts-summary-info>) panel.
  * **&nbsp; Update** &nbsp; Added **Host** and **Co-Host** to the [Brothers](<pts-brothers>) maintenance window.
  * **&nbsp; Update** &nbsp; You can now [Import / Export](<pts-brothers-import>) the **Host** and **Co-Host** assignments on the **Brothers** maintenance window.
  * **&nbsp; Update** &nbsp; Added **Host** and **Co-host** to the [Summary Info](<pts-away-home-talks#SUMMARY>) panel on **Home / Away Talks** maintenance window.
  * **&nbsp; Update** &nbsp; Added **Host** and **Co-host** to the [Home Talk](<pts-editing-home-talk-entries#ASSIGNMENTS>) window.
  * **&nbsp; Update** &nbsp; You can now [Import / Export](<pts-away-home-talks-import>) the **Host** and **Co-Host** assignments on the **Home / Away Talks** maintenance window.
  * **&nbsp; Bug** &nbsp; Fixed bug with [LINESPACING](<pts-line-spacing>) custom script command.

***

![New version icon](<lib/IMG\_NewVersion.png>)**20.0.2 - 2020 Edition (2nd February 2020)**

* &nbsp;
  * Bug: Fixed a bug with the [Modify Talk](<pts-public-talks-tab#MODIFY\_TALK>) button on the **Public Talks** maintenance window. The picture icon next to the theme was not updating to match the current setting for **Has Digital Media**.

***

![New version icon](<lib/IMG\_NewVersion.png>)**20.0.1 - 2020 Edition (1st February 2020)**

* &nbsp;
  * Bug: Fixed bug with the [Check for New Talks](<pts-check-for-new-talks>) feature. This feature was incorrectly setting the **Has Digital Media** for some of the new / revised outlines. At the time of writing (for English) the only talks with official media are #38 and #56. Please review your Public Talks to identify any that have this value set incorrectly (they will have the picture icon next to them in the list of talks).\
\
Sorry for any inconvenience caused.

***

![New version icon](<lib/IMG\_NewVersion.png>)**20.0.0 - 2020 Edition (23rd November 2019)**

* &nbsp;
  * Update: The [Insert Image](<pts-insert-image>) and [Location Map](<pts-congregations#LOCATION\_MAP>) features now support additional image formats. You can now use:\
\
\- **BMP**\
\- **GIF**\
\- **JPG**, **JPEG**\
\- **PNG**\
\- **TIF**, **TIFF**
  * Update: The [Talk Request List](<pts-talk-request-list>) now displays icons against the information in the tree. These icons remind you if the talk as digital media or has been excluded from circulation.
  * Update: You can now **double-click** talk items in the **Public Talks** window to [modify](<pts-public-talks-tab#MODIFY\_TALK>) them.
  * Update: New database **fields** have been added to the **Public Talks Titles** table:\
\
\- **Digital Media**.\
\- **Exclude**\
\- **Exclude From**
  * Update: New controls have been added to the [Add / Modify Talks](<pts-add-modify-talks#HAS\_DIGITAL\_MEDIA>) window for the new fields.
  * Update: The **Public Talk Titles** [Import / Export](<pts-public-talks-tab-import>) feature now includes the new fields.
  * Update: The [Home Talk Entry](<pts-editing-home-talk-entries>) window now indicates if the selected public talk outline has **digital media**.
  * Update: The [Home Talk Entry](<pts-editing-home-talk-entries>) window now filters the drop-down list of talk numbers to omit the excluded outlines. The [Talk History Grid](<pts-editing-home-talk-entries#TALK\_HISTORY>) also does the same filtering.
  * Update: The[ Away Talk Entry](<pts-editing-away-talk-entries>) window has been reorganised and now indicates if the selected public talk outline has **digital media**.
  * Update: The[ Away Talk Entry](<pts-editing-away-talk-entries>) window now filters the drop-down list of talk numbers to omit the excluded outlines.
  * Update: The [Check for New Talks](<pts-check-for-new-talks>) feature now takes in to account the new **digital media** field. It shows a small image next to the theme if it has digital media.

***

![New version icon](<lib/IMG\_NewVersion.png>)**19.0.0 - 2019 Edition (6th June 2019)**

* &nbsp;
  * Bug: Fixed bug where the [TEXT](<pts-insert-text>) custom script command would not word-wrap correctly in the **raw script pane**.
  * Update: Public Talks **no longer** comes installed with **help documentation**. This is to keep the main **setup** executable **file size** to a **minimum**. From now on the application will provide any help topics by taking you to the [online](<https://help-pts.publictalksoftware.co.uk> "target=\"\_blank\"") help documentation instead.\
\
However, a **new feature** has been implemented to allow you to make the help documentation available [offline](<pts-help-menu#DOWNLOAD\_HELP>).\
\
**In addition**, the **installer** will **detect** if you had opted to use offline documentation and will **download** it during the **installation** procedure.
  * Update: Removed obsolete resources from that application that were no longer used.
  * Update: Standardized the order of the various buttons on all the windows so that they were complication with Microsoft guidelines.
  * Update: Removed **Context Help** from the application. However, you can still press **F1** and it will bring up the help topic associated with that window.
  * Update: Added **Help** button to the [Expression Editor](<pts-expression-editor>).
  * Update: [About Window](<pts-help-menu#ABOUT\_PUBLIC\_TALKS>) has had a makeover.
  * Bug: Corrected the [RSS Feed](<pts-help-menu#CURRENT\_NEWS\_RSS>) website link.
  * Bug: The [Custom Script Editor](<pts-manage-custom-reports>) crashed if you resized the application (when no document is open). It does still crash if you resize with a document open though.
  * Bug: The raw script pane did not retain focus when [Cut](<pts-script-editor-context-menu#CUT>) and [Delete](<pts-script-editor-context-menu#DELETE>) operations were performed.
  * Bug: The [Change Font](<pts-change-font>) window was not inserting the **standard colours** for **BANNER**, **COLOUR**, and **HIGHLIGHT** into the [raw script](<pts-editing-scripts#SECTION3\_RAW\_SCRIPT\_PANE>) pane as words.\
\
For example: **COLOUR LIGHT\_RED**
  * Bug: Public Talks was crashing if you tried to **close the application** whilst the **Custom Script Editor** was **open**. You are now prompted to close the editor via a pop-up message.
  * Bug: Fixed a bug with **using multiple criteria** with the [Insert DB Loop](<pts-database-loop>) script command.
  * Bug: **Assignment Editor** was not showing the [Sample Conflict](<pts-assignments#SHOW\_CONFLICTS>) legend in the bottom right corner of the window.
  * Update: The [Congregation Link](<pts-congregations-hyperlinks>) feature now supports **https://** links.
  * Update: The [Congregation Link](<pts-congregations-hyperlinks>) context menu has been changed. It now has three options:\
\
\- Add Hyperlink\
\- Edit Hyperlink\
\- Remove Hyperlink
  * Database: **Sranantongo**

***

![New version icon](<lib/IMG\_NewVersion.png>)**18.0.2 - 2018 Edition (released 12th February 2019)**

* &nbsp;
  * Internal: Updated NuGet Packages for Google Interfaces:\
\
Google.Apis.Calendar 3.1.36.1.1424 -\> 3.1.38.0.1482\
Google.Apis.Auth 1.36.1 -\> 1.38.0\
Google.Apis 1.36.1 -\> 1.38.0\
Google.Apis.Core 1.36.1 -\> 1.38.0

***

![New version icon](<lib/IMG\_NewVersion.png>)**18.0.1 - 2018 Edition (released 2nd July 2018)**

* &nbsp;
  * [Maintenance](<pts-maintain-databases>) Window is now resizeable along with a few other windows.

***

![New version icon](<lib/IMG\_NewVersion.png>)**18.0.0 - 2018 Edition (released 12th March 2018)**

* &nbsp;
  * Minor bug fixes.

***

![New version icon](<lib/IMG\_NewVersion.png>)**17.0.3 - 2017 Edition (released 30th May 2017)**

* &nbsp;
  * Bug: Issue with congregations that had an apostrophe (') in the text. It was raising an error message.
  * Update: Changed the order of the **OK**, **Cancel** and **Help** buttons on a couple of windows (for consistency).

***

![New version icon](<lib/IMG\_NewVersion.png>)**17.0.2 - 2017 Edition (released 24th April 2017)**

* &nbsp;
  * Bug: Issue with Google Calendar authentication and sync.

***

![New version icon](<lib/IMG\_NewVersion.png>)**17.0.1 - 2017 Edition (released 19th April 2017)**

* &nbsp;
  * Update: Should now work with the Microsoft Access 2016 Runtime Engine (not fully tested).
  * Bug: Fixed issue with **decrypting** an **encrypted** *Public Talks* database.
  * Update: Allow Other Fields In Talk [Summary](<options\_summary>) (MantisBT: [0000661](<http://www.publictalksoftware.co.uk/mantisbt/view.php?id=661>)).
  * Update: Making it optional to also synchronize the address of the home-talk (MantisBT: [0000341](<http://www.publictalksoftware.co.uk/mantisbt/view.php?id=341>)).
  * Database: **Arabic**.
  * Database: **Polish**.

***

![New version icon](<lib/IMG\_NewVersion.png>)**16.0.1 - 2016 Edition (released Unknown)**

* &nbsp;
  * Database: **Indonesian**.
  * Database: **Vietnamese**.

***

![New version icon](<lib/IMG\_NewVersion.png>)**14.0.4 - 2014 Edition (released 25th December 2014)**

* &nbsp;
  * Update: Sync the optional Brother assignment to the calendar (MantisBT: [0000343](<http://www.publictalksoftware.co.uk/mantisbt/view.php?id=343>)).

***

![New version icon](<lib/IMG\_NewVersion.png>)**14.0.3 - 2014 Edition (released 5th December 2014)**

* &nbsp;
  * Update: Calendar Interface to be upgraded to use **Google V3 calendar API** (MantisBT: [0000213](<http://www.publictalksoftware.co.uk/mantisbt/view.php?id=213>)).\
\- All Google Calendar users will have to run the [authorization](<pts-google-calendar#authenticate>) process\!\
\
Please click on the MantisBT links to read about the changes made to the program.

***

![New version icon](<lib/IMG\_NewVersion.png>)**14.0.2 - 2014 Edition (released 18th August 2014)**

* &nbsp;
  * Bug: Google calendar won't update when changes are made to the schedule (MantisBT: [0000286](<http://www.publictalksoftware.co.uk/mantisbt/view.php?id=286>)).\
\
Please click on the MantisBT links to read about the changes made to the program.

***

![New version icon](<lib/IMG\_NewVersion.png>)**14.0.1 - 2014 Edition (released 4th July 2014)**

* &nbsp;
  * Bug: Certain fonts that supported Chinese characters were not displaying correctly in the Script Editor.
  * Bug: Updated the Script Editor to copy / paste UNICODE text instead of ANSI text. This means you can copy / paste text that includes Chinese characters etc..
  * Bug: Fixed some of the help topic links. They were going to the wrong topics\!
  * Update: Several translations have had minor revisions. Thank you brothers\!

***

![New version icon](<lib/IMG\_NewVersion.png>)**14.0.0 - 2014 Edition (released 16th June 2014)**

* &nbsp;
  * Bug: Allow standard windows copy/paste shortcuts in talk list field  (MantisBT: [0000278](<http://www.publictalksoftware.co.uk/mantisbt/view.php?id=278>)).
  * Update: Change the **look and feel** of the application through several Window styles.
  * Update: Consolidated several preference pages into one property grid.
  * Update: Add Flexibility to Script / Rendering Windows (MantisBT: [0000225](<http://www.publictalksoftware.co.uk/mantisbt/view.php?id=225>)).
  * Update: Ribbon interface (MantisBT: [0000217](<http://www.publictalksoftware.co.uk/mantisbt/view.php?id=217>)).
  * Update: Implemented [span\_to](<pts-expression-editor#span-to>)(main\_string, separator\_string) expression function (MantisBT: [0000207](<http://www.publictalksoftware.co.uk/mantisbt/view.php?id=207>)).\
\
Please click on the MantisBT links to read about the changes made to the program.

