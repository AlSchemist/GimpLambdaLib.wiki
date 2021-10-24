Introducing the free Gimp lambda library code-named GimpλLib 1.0 powered by AlSchemist. This library offers more than five thousand lines of Script-Fu code for Gimp, an open source image editing and retouching tool. Moreover, the Greek letter λ of the λLib symbolizes the Lisp lambda-calculus in its interpreted and untyped dialect TinyScheme.

In addition, AlSchemist develops, tests and optimizes the λLib for the Gimp 2.10.28 Script-Fu console on Microsoft Windows 10:

* On Linux, do not use writeCrLf in 0ts-stdio.scm but use the Unix-based primitive file-glob to search files according to a joker *;
* On Windows, use writeCrLf and prefer file-global in 0ts-stdio.scm

# 1. Download the Gimp lambda library

Thus, AlSchemist delivers the free open source GimpλLib library in zipped .scm (Scheme TinyScheme Script-Fu) source code:

***

# 2. Install the GimpλLib

As a result, unzip the GimpLambdaLib.zip archive wherever you want.
Then copy the `*.scm` scripts to the user’s Gimp scripts folder

`C:\Users\YourUserName\AppData\Roaming\GIMP\2.10\scripts`

First, in the above path replace “YourUserName” with your user name on Windows 10.
More precisely, the installation is à la carte. If you move a .scm elsewhere, in this case the Script-Fu console will not load the moved .scm
***
## 2.1 Architecture of the Gimp lambda library by rank

The reason for which you must keep at least 0srfi-030-comment .scm  is that its module implements block comments. Otherwise the other .scm will cause syntax errors for each block comment. This is why this source file is said to be of zero rank. So its name begins with “0“. Thus it is located at the top of the source files according to ascending alphabetical sorting.

Finally, the only source file of rank three is 3srfi-006-string-port.scm. Commented at 84.6%, it essentially documents the string-port natively available in Script-Fu. You can move this .scm elsewhere. Because it only provides the demonstration of compatibility with the SRFI-6. See the notion of SRFI in the next chapters.

The loading time of Gimp and its Script-Fu console is slightly increased by five seconds for loading .scm scripts.

After modifying a scm script, it is not useful to close Gimp to reopen it because it takes a long time. You can only close the Script-Fu console. Then reopen the console to take into account the modifications of the script. The script should have been saved on the hard disk by Ctrl+S in the Notepad++ text editor.
***
## 2.2 Uninstalling the GimpλLib

If you want to uninstall this library, move the λLib scripts .scm elsewhere than the user’s scripts folder or delete them.

Since the λLib does not modify neither the GUI user interface of Gimp nor the PDB, there are no other impacts to Gimp than the addition or the removal of .scm interpreted when Gimp is starting. The λLib never invokes script-fu-register .

***
# 3. Usage of the Gimp lambda library in the Script-Fu console

Gimp menu “Filters” > “Script-Fu” > “Console”[b]
In both French and English, the keyboard shortcut is the same: Alt+R S C
You need to wait for about 5 seconds for the loading of the λLib.

A flashing cursor is displayed in the input area of ​​the Script-Fu console above the “Help” button and to the left of the “Browse …” button. You are invited to enter a Script-Fu function.
***
## 3.1 What is the version of Gimp?
To start, type in the input box of the Script-Fu console the gimp-version function in parentheses without parameters:

`(gimp-version)`

And validate with the keyboard key “Enter”
; -> Script-Fu displays the list containing the version as a string between double quotes in a list between parentheses:

`("2.10.28")`
***
## 3.2 List of GimpλLib features
Then, enter the keyword “features ” in plural between two stars “*” without parentheses and validate by “Enter”
`*features*`

It is true that parentheses are only required for calling a function, not for a global variable or constant like *pi*
;-> Script-Fu displays:

`(tinyscheme srfi-0 srfi-1 srfi-2 srfi-6 srfi-8 srfi-9 srfi-13 srfi-23 srfi-30 srfi-32 srfi-47 srfi-60 srfi-66 srfi-111)`
***
## 3.3 Features of the basic legacy library supplied with Gimp
Before installing the λLib, with the basic library, you would get only the two-part list:
`(srfi-0 tinyscheme)`
***
## 3.4 Scheme Requests for Implementation
SRFI, followed by a number, groups together a category of Scheme functionalities alongside the RnRS standards with n between 4 and 7.

The λLib fixes the bug  else  according to the implementation of SRFI 0 cond-expand, which is very little (it’s an euphemism) used by authors of Scheme libraries.

TinyScheme in the Gimp Script-Fu plugin is more or less in the R4RS à R5RS movement.
The last one in the *features* list is over a hundred. SRFI-111 on the box/unbox theme falls under the R7RS umbrella with an R5RS compatible implementation.
