# Table of Contents
* [Introduction]()
  * [Introduction]()
  * [Introduction]()
* [Introduction]()
  * [Introduction]()
  * [Introduction]()

# Introduction

The CheckLog macro reviews the current SAS log, external logs, or a directory of logs for issues, including lines with error, warning, invalid, or uninitialized messages. Further, additional messages have been identified that can be associated with issues, and some messages are ignored. CheckLog has several additional arguments for managing input, notifications, and how the macro operates.

## Dependencies

* DirList.sas
* NObs.sas

## Features

* Check the current log, an external log, or a directory of logs, including subdirectories (requires the DirList macro program).
* Set the extension that is used in directory mode.
* Add keywords to the search.
* Exclude specific phrases, stored in a permanent data set.
* Notify users by pop-up message, sound, or email.
* Include additional detail in notifications.
* Recreate the log in the current interactive SAS session by overwriting the current log with the imported log.
* Abort the current SAS session when issues are found.
* Execute the macro from a keyboard shortcut or via a Windows icon or context menu (see Scripts page).
* Support for UNIX, z/OS, OpenVMS, and Windows.
* See the Arguments page for more details.
* **Note:** In Enterprise Guide, CheckLog cannot export the current log. See the Enterprise Guide page for more details.

## Issues Identified

The following keywords and phrases are identified by the CheckLog macro as issues.

* Keywords: ERROR, WARNING, INVALID, UNINITIALIZED
* Conversion
  * CHARACTER VALUES HAVE BEEN CONVERTED TO NUMERIC VALUES
  * NUMERIC VALUES HAVE BEEN CONVERTED TO CHARACTER VALUES
* Format
  * AT LEAST ONE W.D FORMAT
* Graph
  * OUTSIDE THE AXIS RANGE
* Input
  * LOST CARD (input/infile data step)
  * NEW LINE WHEN INPUT
  * ONE OR MORE LINES WERE TRUNCATED (PROC IMPORT issue)
* Math
  * DIVISION BY ZERO DETECTED
  * MATHEMATICAL OPERATIONS COULD NOT BE PERFORMED
  * MISSING VALUES WERE GENERATED
* Merge
  * MERGE STATEMENT HAS MORE THAN ONE DATA SET WITH REPEATS OF BY VALUES
* SQL
  * THE EXECUTION OF THIS QUERY INVOLVES PERFORMING ONE OR MORE CARTESIAN PRODUCT JOINS THAT CAN NOT BE OPTIMIZED
  * THE QUERY REQUIRES REMERGING SUMMARY STATISTICS BACK WITH THE ORIGINAL DATA
* Syntax
  * A CASE EXPRESSION HAS NO ELSE CLAUSE
  * THE MEANING OF AN IDENTIFIER AFTER A QUOTED STRING MAY CHANGE

## Issues Ignored

The following phrases are excluded from identification as issues. All keywords found in comments are excluded. However, CheckLog does not attempt to reconcile multi-line comments, which brings me back to the point above: avoid use of the keywords or mask their use. Masking the keywords in multi-line comments avoids identification of the comment as an issue. The specific messages excluded include variable messages, a couple of SAS-generated messages, and library messages which will result in more serious issues if they are used.

* Variable Messages
  * "_ERROR_ = 0"
  * "IF _ERROR_"
  * "Set the error detection macro..."
* SAS Messages
  * "The macro … completed compilation without errors."
  * "Your system is scheduled to expire on..."
  * "Errors printed on page..."
  * "Unable to copy SASUSER registry to WORK registory..."
* Library Messages
  * "Error in the libname statement..."
  * "Only available to users with restricted session privilege..."
  * "The account is locked..."
  * "Unable to clear or reassign the library..."
  * "Unable to copy the SASUSER registry to work registry..."
  * "User does not have appropriate authorization level for..."

The last set of library messages was excluded because in the environment in which I developed the macro, a default autoexec ran with SAS that assigned several libraries I did not have rights to access. Since I could not modify the autoexec or disable the attempt to assign these libraries, these messages were useless when identified as issues. Further, libraries may or may not be used in any given program, and if they are used, other errors will indicate the source of the problem.

## References

* Augustine, Aaron. (2010). SAS® Code Validation: L.E.T.O Method [PDF]. http://support.sas.com/resources/papers/proceedings10/083-2010.pdf
* Foley, Malachy J. (2005). MERGING vs. JOINING: Comparing the DATA Step with SQL [PDF]. http://support.sas.com/resources/papers/proceedings09/036-2009.pdf
* Kuligowski, Andrew T. (2005). In Search of the LOST CARD [PDF]. http://www2.sas.com/proceedings/sugi30/058-30.pdf
* Slaughter, Susan J. & Delwiche, Lora D. (1997). (E)rrors, (W)arnings, and Notes (Oh My): A Practical Guide to Debugging SAS Programs [PDF]. http://www2.sas.com/proceedings/sugi22/BEGTUTOR/PAPER68.PDF
* [The top 10 errors, notes and warnings that prompt DATA step programmers to call SAS Technical Support](http://blogs.sas.com/content/supportnews/2011/04/13/the-top-10-errors-notes-and-warnings-that-prompt-data-step-programmers-to-call-sas-technical-support/)

# Documentation 

## Arguments

Given its capabilities, CheckLog has a number of arguments. The arguments generally fall into three categories: input, reporting, and operational arguments. All arguments are optional. If no options are specified, the macro checks the current log, outputs issues to Log_issues, and issues a pop-up message with the status of the log.

For users new to macro programs, positional arguments do not require the use of the argument name when specifying a value, but they have to be in the same order specified by the macro program. Keyword arguments require the use of the argument name followed by an equal sign and the desired value (e.g., pm=Y). In my macros, any arguments that are “binary” (“yes” and “no”), can be specified with the full length value or 1 character (“yes” or “y” or even “yup” work). Here are three examples of the use of positional and keyword arguments using CheckLog:

/* Positional argument */
%CheckLog(C:\dir\example.log);
/* Keyword arguments */
%CheckLog(pm=E, abort=Y);
/* Both types of arguments */
%CheckLog(C:\dir\example.log, abort=Y, pm=E);
Input Arguments
The following arguments manage what is sent to CheckLog to include or exclude from the review.

    LOG – The log to check, either blank (current log), a specific file (with the directory), or a directory that contains logs. Note that the extension “log” is searched for in a directory, and can be overwritten by the EXT= argument (see below).
    EXT= – When reviewing directories, this argument specifies the extension to use to identify files to include in the review, defaulted to LOG. Another common alternative is simple TXT.
    SUBDIR= – Search subdirectories using the DirList macro. This macro can only be used on Microsoft Windows. N = No, do not search subdirectories (default); Y = Yes, search subdirectories (requires DirList macro).
    KEYWORD= – This argument can be used to list additional keywords to include in the search for issues. Keywords used in non-SAS logs or in user-specified issues can be added. For example, the terms CAUTION or ALERT may be used in non-SAS logs or user-specified issues. Note: The order of the words listed matters. The words listed first will be searched for last and will overwrite any other words found prior. Thus, the first word should have the highest priority. Of course, the keywords in the macro program will overwrite user-specified keywords (e.g., “ERROR” will always trump the words in the KEYWORD= argument).
    EXCLUDE= – As noted above, this argument can be used to exclude specific phrases as issues. The user specifies a data set that contains a variable named LogText, which contains specific messages to exclude. If the variable name is not LogText, specify the variable named after the data set name in the argument, followed by a space (e.g., work.exclusions list).

Initially, I used the EXCLUDE= option to exclude SAS’s expiration warnings, but I eventually wrote that exclusion into CheckLog. The variable named selected by default, LogText, is the same variable name used in the output data set from CheckLog. Therefore, once a user identifies a false issue, they can use the output from CheckLog to write those messages out to a permanent data set to use as an exclusion data set.

The EXCLUDE= argument can be used when non-issues are encountered that cannot be filtered based on a simple rule (e.g., a data set name unavoidably contains the word “error”). It is NOT recommended that this feature be used to circumvent code revision for easily-avoided issues. Note that data set options can be applied with this argument, so a master file with exclusions can be used and filtered:

%CheckLog( C:\dir\test.log, Share.Log_exclusions(where=(Program="Claims")) Text );
Reporting Arguments
The following are reporting arguments, in which the macro notifies the user (e.g., via a data set or a pop-up message) whether any issues were found. Some of these arguments require simple Yes/No values, but some have a third option, E, which indicates that the behavior should occur only when issues (Errors) are found.

    OUT= – The name of the output issues data set, defaulted to Log_issues. This argument is automatically set to Logs_w_issues when checking a directory of logs.
    PM= – A pop-up message is used when running SAS in interactive mode to notify the user of the status of the log. This argument determines the behavior of this pop-up. Valid values: N = No, never display a pop-up message; Y = Yes, always display a pop-up message (default); E = Error-only, display a pop-up only when issues are found.
    SOUND= – Optionally, a sound can be output, which varies depending on the status of the log. A sound like “Hurray!” and “Uh-oh” were selected based on the status of the log. This option can only be (successfully) used with Microsoft Windows©. Valid values: N = No, never display a pop-up message; Y = Yes, always display a pop-up message (default); E = Error-only, output a sound only when issues are found.
    RELOG= – This option recreates (“relogs”) the SAS log as if the current interactive SAS session had run the program. It overwrites the current log with the imported log, after CheckLog outputs notes regarding the status of the log. This is best used for reviewing logs output from batch mode. Valid values: N = No, do not overwrite the current log (default); Y = Yes, overwrite the current log with the imported log; E = Error-only, overwrite the log only when issues are found.
    PRINT= – Print the identified issues to the output, defaulted to No
    TO= – An email can be sent listing the types of issues encountered. Specify an email address in this field to output an email. Note that email addresses are not validated by CheckLog, and the user is responsible for gaining authorization to use email and permission to send email to the recipient. Email support must be set up in SAS to use this function.
    CC= – Specifies a CC email address. See above. Note that BCC is not supported for reasons regarding privacy noted below. The CC argument will not work without the TO argument.

A Warning Regarding Email and Privacy Laws
A warning regarding email and privacy laws, such as the Health Insurance Portability and Accountability Act of 1996 (HIPAA): Given the sensitivity of healthcare data and the transparency and ease-of-interception of plain-text emails, the CheckLog macro program, by design, does NOT included specific issue messages or related notes, nor does it include BCC recipients. Log lines with the term “error” can include patient information, and emailing this information would likely violate privacy laws, such as HIPAA. Any users who attempt to overcome this limitation risk personal responsibility for violating laws such as HIPAA. For more information on HIPAA, please visit the U.S. Department of Health and Human Services website at http://www.hhs.gov/ocr/privacy/.
Operational Arguments
The following arguments modify how CheckLog operates. Using these options, the user can fine-tune how CheckLog operates and output additional information.

    LOGDEF= – The setting for PROC PRINTTO log= when CheckLog turns the log back on, defaulted to LOG, which is the "default"
    DIREXT= – When reviewing directories, this argument specifies whether to include the full directory and extension of the file in the output data set. By default, only the name of the log (e.g., “test” for the file “C:\test.log”) is included in the output data set. When DIREXT is set to Y, it adds both the directory and extension. Valid values: N = No, do not add directory and extension (default); Y = Yes, add directory and extension.
    SHADOW= – Occasionally the user may wish to check a log for a program that is still running. In this situation, it is necessary to make a copy of the log before associating with it using the FILENAME function; thus a copy of the log is necessary before importing it. This argument is now set to Y by default, and to maintain backward-compatibility, it is left in the list of arguments. Users can still turn it off if desired, especially if the user is not allowed to execute operating system commands. Valid values: N = No, do not make a copy of the log; Y = Yes, make a copy of the log (default).
    ABORT= – Determines whether or not the following program is aborted. This is useful to halt a long program and alert the user that there are issues. Valid values: N = No, do not abort program when issues occur (default); Y = Yes, abort program when issues occur.
    TEST= – To test CheckLog, set the test argument to “test” (i.e., test=test). During normal usage, CheckLog turns off the log in order to avoid detecting issues and phrases within its own execution and to avoid outputting irrelevant processing in the log. In test mode, it leaves the log on and does not delete temporary data sets. Additionally, the extra data set Log_keywords is output for troubleshooting.

CAUTION: The ABORT= option may have undesirable results, especially in SAS 9.1. Please use it with care and thorough testing. In version 9.1.3, it has been identified that when the abort option is specified and used in a program, then the CheckLog macro program is used from a keyboard shortcut, SAS crashes. There is no known workaround and it appears to be a bug in SAS 9.1.3. To abort macro programs, it is much more stable to use the ISSUES macro variable that is output from CheckLog, as in the following statement, which ends the macro program but not the code that follows the macro call:

%if &ISSUES>0 %then %return;

## Example Issues

Example code that demonstrate some of the issues that can be caught by the macro. Some of these issues are difficult to identify or are rare, and I have tried to compile a list of the stranger examples.

The following are samples of issues that occur in the SAS log that may be difficult to replicate or discover.
Meaning of an Identifier After Quoted Text
/* Incorrect */
data _null_;
    format F LongName 8.;
    F=42;
    put "NOTE: The value of F is"F;
    put "NOTE: The value of LongName is"LongName;
run;

/* Correct */
data _null_;
    format F LongName 8.;
    F=42;
    put "NOTE: The value of F is" F;
    put "NOTE: The value of LongName is" LongName;
run;
Merge with Repeats of BY Values
/* Test data set 1 */
data alfa;
    input id $ v1 8.;
    format id $10. v1 8.;
datalines;
A21 8
A25 24
A25 22
A25 76
;
run;

/* Test data set 2 */
data beta;
    input id $ v4 8.;
    format id $10. v4 8.;
datalines;
A21 55
A25 4
A25 91
A25 38
;
run;

/* Test merge with repeats of BY values */
data alfabeta;
    merge alfa(in=in1) beta(in=in2);
    by id;
    if in1 and in2;
run;

/* SQL version with different record count */
proc sql;
    create table alfabeta(drop=id1 id2) as
    select coalesce(id1, id2) as ID, *
    from alfa(rename=(id=id1)), beta(rename=(id=id2))
    where alfa.id1=beta.id2
    ;
quit;
Outside Axis Range
/* Example from Quentin */
data a;
    infile cards;
    input day score;
    format score percent.;
cards;
1 .8
2 .9
3 1.5
4 .9
5 .8
;
run;

axis1 order=(0 to 1 by .1);

symbol1 i=join v=none;

proc gplot data=a;
    plot score*day / vaxis=axis1;
run; quit;

## Example Usage

The following examples demonstrate how CheckLog can be used.
Current Log
Note: Checking the current log in Enterprise Guide is a bit different than in Base SAS. See the Enterprise Guide page for details.

Simply leave the first argument blank to check the current log.

%CheckLog;

The macro can also be set to a keyboard shortcut by defining a keyboard shortcut (hit F9 on Windows) to the following:

gsubmit '%checklog;'

Using the keyboard shortcut (I use SHIFT+F6, since F6 is the shortcut for the log window) will always check the current log. This is very useful for development or review of another programmer's code.
External Log
Specify the specific directory, file name, and extension of the log to check in the first argument:

%CheckLog(C:\Dir\SubDir\Test.log);

It may also be helpful, when checking non-SAS logs, to specify additional keywords to search for:

%CheckLog(C:\Dir\SubDir\Test.txt, keyword=caution);

For more examples on the KEYWORD= argument, see below.
Directory of Logs
Specify the directory to check in the first argument:

%CheckLog(C:\Dir\SubDir\);

Depending on what you want to do with the output, it may be useful to see the actual file names instead of the SAS data set names of the logs that are imported and have issues. Use the DIREXT=Y argument to switch to the full path and file name.

%CheckLog(C:\Dir\SubDir\, dirext=Y);

By default, the macro searches for files with the LOG extension when searching a directory. To change that, use the EXT= argument.

%CheckLog(C:\Dir\SubDir\, ext=txt);

To also scan for subdirectories within a directory (Window only), specify the SUBDIR=Y argument.

%CheckLog(C:\Dir\SubDir\, subdir=Y, ext=txt);
Specify the Output Data Set Name
Use the OUT= argument to change the output data set name.

%CheckLog(out=Current_Log);

%CheckLog(C:\Dir\SubDir\Test.txt, out=Test_Log);

Note: This will not work when reviewing a directory. Each imported log will take the name of the original file name, modified to work as a SAS data set name (e.g., dashes and spaces convert to underscores).
Add Custom Keywords
Users may wish to review non-SAS logs or user-defined issue keywords (e.g., CAUTION). Use the KEYWORD= argument to specify additional keywords.

%CheckLog(C:\Dir\SubDir\External.log, keyword=CAUTION);

More than one word can be specified.

%CheckLog(C:\Dir\SubDir\External.log, keyword=CAUTION ALERT);
Exclude Phrases
In order to exclude specific phrases, store the phrases in a data set. It would be wise to use a permanent data set.

%CheckLog(exclude=Share.Log_Exclusions);

By default, the macro looks for a column named LogText. To override this, specify the variable name after the data set name:

%CheckLog(exclude=Share.Log_Exclusions ExcludePhrases);

Note: Data set options can be used. For example, if a data set with phrases to exclude is shared between programs, the user could filter the excluded phrases by program:

%CheckLog(exclude=Share.Log_Exclusions(where=(program="ParticularProgram.sas")) );

WARNING: Do not exclude phrases searched for by the CheckLog program. This feature is best used for phrases that cannot be excluded in general, like when data set names include the word "ERROR" in the name. To exclude the phrases that CheckLog searches for would be to circumvent the purpose of the macro. Nonetheless, this can be done and it is best to do so in the actual macro code. Simply comment out the particular search to exclude.
Notifications
It's not always necessary to pop-up a message about the status of the log for the user to review.

To turn the pop-up message off, use the PM= argument.

%CheckLog(PM=N);

To turn it on only when issues are present, use PM=E (short for "errors only"):

%CheckLog(PM=E);

Additionally, the user can output sound (Microsoft Windows only) using the SOUND= argument. This accepts the same arguments as the PM= argument.

%CheckLog(sound=E);

The particular sounds were selected to sound like "hurray!" and "uh-oh!", depending on the results.

Users can also send an email as part of the notification. Simply specify a TO= address and optionally a CC= address. BCC is not available.

%CheckLog(to=me@example.com);

Here are samples of what the email would look like, depending on the type of check: Sample Emails.
Reviewing the Results
If the log is checked automatically or in a batch file, it is difficult to read through the text file output for issues. To re-create the log in the current interactive SAS session, use the RELOG= option. (The PM argument is set to N since the user probably knows the log has issues and there's no need for the pop-up message.)

%CheckLog(C:\Dir\SubDir\Test1.log, pm=n, relog=Y);

Note that this feature does nothing when checking a directory of logs.

As noted above, during directory mode, the user has the option to output the name of the SAS data set name of the imported log (default) or the full directory and file name for the logs that have issues.

%CheckLog(C:\Dir\SubDir\, dirext=Y);

This option may be useful when completing additional processing on the logs. If the user needs the SAS data set name, it is available; however, the user may need the full directory, file name, and extension instead. For example, if the CheckLog macro is used to notify a non-SAS user about issues in the log when run in a batch program, the user may not use SAS to review the logs and would prefer to have a list of file names to review.

To test or review the macro itself, turn on the test feature using the TEST= argument.

%CheckLog(test=test);

Note: Typically this type of argument is simply a Yes/No flag (Y/N); however, given the nature of the macro, I wanted to use something longer and different in case of user error. Since the macro could actually find itself within the log, this would provide confusing or even meaningless results.
Conditional Processing
The user can abort the currently running SAS code if an issue is encountered. (Caution: This feature causes version 9.1.3 to crash when CheckLog is used from a shortcut after a prior run has aborted.)

%CheckLog(abort=y);

This is similar to using the ERRORCHECK=STRICT and ERRORABEND options, but the CheckLog macro could provide more information instead of simply halting SAS. For example, instead of simply cancelling the code without any notification, CheckLog can send the user an email:

%CheckLog(abort=y, to=me@example.com);

If cancelling the program is necessary during the execution of a macro program, it is safer to do the following instead of using the abort option:

%if &ISSUES>0 %then %return;

The ISSUES macro variable contains the total number of issues encountered in the log(s) and can be used to write conditional code after the CheckLog macro executes. For example, if a program encounters an issue using one method for processing the data, the program could try to execute a different program to resolve the issue before continuing.

%CheckLog;
%macro ConditionalProcess;
    %if &ISSUES>0 %then %do;
        %include "C:\Dir\SubDir\OtherProgram.sas";
    %end;
%mend ConditionalProcess;
%ConditionalProcess;
"Buffered" Arguments
Specific arguments are "buffered" in the sense that they are scanned one item at a time by the CheckLog macro. These arguments allow for more than one value. For example, if the user wants to email two people, specify both email address in the TO= argument separated by spaces. Here are the buffered arguments:

    KEYWORD=
    TO=
    CC=

The EXCLUDE= argument could be listed here, except it scans for two different things and only scans twice. The macro looks for the data set name and the variable name (if specified).

Note: I use the term "buffer" based on the common usage of a macro program option called PARMBUFF, the use of which usually requires the macro program to iterate through each value based on a set of delimiters (e.g., commas or spaces). Essentially, PARMBUFF can be used to replace all macro arguments. For more on this topic, read these articles: %MACRO statement, SYSPBUFF Automatic Macro Variable,  A PARMBUFF Parsing Macro.
Flag Arguments
The following arguments are simply Y/N (for Yes/No) flags:

    DIREXT
    PM
    SOUND
    RELOG
    ABORT

The TEST= argument is sort of a flag. As mentioned above, I wanted it to be more difficult to run the macro in test mode to avoid any confusion, so the "Yes" value is actually "test" (lower case).
Use Everything
It's not possible to use every feature in one piece of code, but here are two examples of using most of the features in one go:

/* Check a specific log */
%CheckLog(C:\Dir\SubDir\Test_Log.txt, keyword=Caution Alert, exclude=Share.Log_Exclusions(where=(program="TEST_LOG")) IgnorePhrase, pm=E, sound=Y, to=me@example.com you@example.com, cc=them@example.com, relog=Y, abort=Y, test=test);

/* Check a directory */
%CheckLog(C:\Dir\SubDir\, subdir=Y, ext=txt, dirext=Y, keyword=Caution Alert, exclude=Share.Log_Exclusions(where=(location="DIR\SUBDIR")) IgnorePhrase, pm=E, sound=Y, to=me@example.com you@example.com, cc=them@example.com, abort=Y, test=test);

Note that the abort option isn't really doing anything if you only submit the CheckLog macro.

### Sample Emails

Sample emails that can be sent

Here are some examples of what the emails from CheckLog look like:
Example 1
[Subject: CheckLog: No Issues Detected]
The following log or directory was checked: C:\Dir\SubDir\Code.log
There are no issues in the log.
Example 2
[Subject: CheckLog: Issues Detected]
The following log or directory was checked: C:\Dir\SubDir\Log1.txt
There are issues in the logs. Please check Log_issues for a list of logs with issues.

Summary:

  Error = 2
  Warning = 1

To review the code in SAS, submit the following program:

   %CheckLog(C:\Dir\SubDir\Code.log);
Example 3
[Subject: CheckLog: Issues Detected]
The following log or directory was checked: C:\Dir\SubDir\
There are issues in the logs. Please check Logs_w_issues for a list of logs with issues.

Logs with issues:

   C:\Dir\SubDir\Log1.txt
   C:\Dir\SubDir\Log2.txt

To review the code in SAS, submit the following program:

   %CheckLog(C:\Dir\SubDir\);
