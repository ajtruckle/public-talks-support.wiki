# Plain / Option Loop

| ![Option / Counter Loop button](<lib/DLG\_Option\_Counter\_Loop\_Button.jpg>)Click **Plain / Option Loop** on the **SYSTEM** ribbon panel to display the Insert Option / Counter Loop window. Read more: [*Command Syntax*](<pts-script-syntax-loopas>) |
| --- |


![Option / Counter Loop Window](<lib/MAP\_DLG\_Option\_Counter\_Loop.jpg>)

Use this type of loop to iterate through a **fixed set of values** or **number sequence**. You must press **Insert** (or **Update** if editing an existing command) for your changes to be applied to the current script in the editor.

To learn more about the features of this window, glance down the table below or highlight the control you are interested in by clicking on the screenshot above.

***

**Variable to hold value at each loop**

Type in or select the variable that you want to use to hold the loop **iteration value**. For example:

![Using variable value in counter / option loop](<lib/DLG\_Option\_Counter\_Loop\_Example1.gif>)

(Example 1)

***

**Use row counter**

Set this option if you would like to retain the **number of rows** within the loop. This is probably more useful for when you are using a variable containing an unknown set of options, or the numeric counter with a dynamic set of values (as opposed to literal). For example:

![Use row count in option / counter loop](<lib/DLG\_Option\_Counter\_Loop\_Example2.gif>)

(Example 2)

***

**From options list**

You can loop a set of values by either using a user defined set of literal values (see example 1) or an existing variable which contains a set of comma delimited values (see example 2).

***

**Counter**

You might prefer to use a numeric counter. Basically, you set the **start**, **end** and **increment** values as required.

![Script using numeric counter](<lib/DLG\_Option\_Counter\_Loop\_Example3.gif>)

(Example 3)

***

## Please Note

* You can omit the increment; it defaults to 1.
* The **start**, **end** and **increment** expressions are not limited to whole numbers (integers); they can be **floating-point numbers** as well. They can even go backwards using a negative ‘increment’ (decrement\!). As long as you can get from the start to the end by applying the increment, it will work.
* Plain counter loops are **static** loops. That means that the **start**, **end** and **increment** expressions are evaluated **once** at the beginning of the loop, using current variable values, and the list of values that the loop will walk is built in advance. Changing the value of variables used within the **start**, **end** or **increment** expressions during the loop will have no effect on how many loops or what values are used in subsequent iterations.
