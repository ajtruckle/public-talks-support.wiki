# Support Files

Public Talks uses a **Microsoft Access Database**. This database comes in to formats:

* Microsoft Access 2003 format (**MDB**)
* Microsoft Access 2007 / 2010 format (**ACCDB**)

The Operating System (**Windows 7** or **higher**) natively supports the **32 bit MDB database driver**. Thus you should have no issues if you run Public Talks in this configuration. Also, if you have **Microsoft Access 2013** (or **higher**) installed then you might be able to run Public Talks without any issues.

However, if Public Talks won't run or you are using another configuration then you more than likely need the support files installed.

| It should be noted that specific features will require the support files to be installed. These are: [Compact Database](<pts-compact-database>) [Convert Database](<pts-convert-database>) [Database Security](<pts-database-security>) |
| --- |


## &#54;4 Bit Edition

Firstly, you should be aware of which [bit edition](<pts-64bit>) of Public Talks you are using. Please click the link to read more.

***

## Microsoft Access Runtime

If you find Public Talks won't run then you will most likely need to install the **Microsoft Access Runtime**. There are three downloads available:

* **Microsoft Access 2013** ([download](<https://www.microsoft.com/en-us/download/details.aspx?id=39358> "target=\"\_blank\""))
* **Microsoft Access 2016** ([download](<https://www.microsoft.com/en-us/download/details.aspx?id=50040> "target=\"\_blank\""))

On each download page you will be able to select a **32 bit** or **64 bit** setup.

![Note Icon](<lib/IMG\_Note.png>)According to the [official documentation](<https://docs.microsoft.com/en-us/office/troubleshoot/access/cannot-use-odbc-or-oledb> "target=\"\_blank\"") the **Microsoft Access Database Engine 2010 Redistributable** is no longer suggested as a recommended solution because Office 2010 has reached the end of the Microsoft Support Lifecycle.

***

## Microsoft Access Database Engine Redistributable

In some circumstances Public Talks will **not run** even if you have **Microsoft Access** installed. This is most likely down to the fact that your version of Access was **Click-to-Run** install. In this situation you will need to&nbsp; install the relevant **Microsoft Access Database Engine**. Then Public Talks should run OK. There are two downloads available:

* **Microsoft Access Database Engine 2016 Redistributable** ([download](<https://www.microsoft.com/en-us/download/details.aspx?id=54920> "target=\"\_blank\""))

On each download page you will be able to select a **32 bit** or **64 bit** setup.

![Note Icon](<lib/IMG\_Note.png>)According to the [official documentation](<https://docs.microsoft.com/en-us/office/troubleshoot/access/cannot-use-odbc-or-oledb> "target=\"\_blank\"") the **Microsoft Access Database Engine 2016 Redistributable** is not provided as a recommended solution for the indicated scenarios as both the Access Database Engine 2016 and M365 Apps use the same major version identifier (16.0) which may introduce unexpected behaviours. Office side-by-side detection will also prevent the installation from proceeding if this scenario is detected.

Please [contact](<pts-contact-form>) me of any broken download links or if you are using Microsoft Access 2019 as I have not added support for it yet.

***

## Microsoft .NET Framework Runtime

Calendar Synchronization required the **Microsoft .NET Framework** **Runtime** (version **4.6.2** or **higher**) to be installed. Here are some download links:

* **.NET Framework 4.6.2** ([download](<https://dotnet.microsoft.com/download/dotnet-framework/net462> "target=\"\_blank\""))
* **.NET Framework 4.7.2** ([download](<https://dotnet.microsoft.com/download/dotnet-framework/net472> "target=\"\_blank\""))
* **.NET Framework 4.8** ([download](<https://dotnet.microsoft.com/download/dotnet-framework/net48> "target=\"\_blank\""))

All .NET Framework downloads are available from [here](<https://dotnet.microsoft.com/download/dotnet-framework> "target=\"\_blank\"").
