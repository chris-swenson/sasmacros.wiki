Welcome to my SAS macro program repository! The best way to explore the macros available here is to search the site or review the [categories](https://github.com/chris-swenson/sasmacros/wiki/Categories).

The macros on this site were developed using Base SAS 9.1.3, Base SAS 9.2, and SAS Enterprise Guide 9.3 on Windows. Many may work on non-Windows platforms. Before using any macro in production, please review the code, check for dependencies, and test the macro for compatibility within your system.

Feel free to [contact me](https://docs.google.com/forms/d/e/1FAIpQLSeY7vQptoFP2baYQwYwG8alY1f4WL73K11d6iZ2lhOVlZqbAw/viewform) if you have any questions or feedback regarding these macros.

# Categories

* [Arcane Code](https://github.com/chris-swenson/sasmacros/wiki/Arcane-Code)
* [Code Generation](https://github.com/chris-swenson/sasmacros/wiki/Code-Generation)
* [Code Helpers](https://github.com/chris-swenson/sasmacros/wiki/Code-Helpers)
* [Data Quality](https://github.com/chris-swenson/sasmacros/wiki/Data-Quality)
* [Fun](https://github.com/chris-swenson/sasmacros/wiki/Fun)
* [Functions](https://github.com/chris-swenson/sasmacros/wiki/Functions)
* [Interactive](https://github.com/chris-swenson/sasmacros/wiki/Interactive)
* [Macro Variable Manipulation](https://github.com/chris-swenson/sasmacros/wiki/Macro-Variable-Manipulation)
* [Special Requests](https://github.com/chris-swenson/sasmacros/wiki/Special-Requests)
* [Stored Processes](https://github.com/chris-swenson/sasmacros/wiki/Stored-Processes)

# Documentation

* Arguments: The header of each macro contains a list of arguments and a short description of the argument. Additionally, most arguments are validated as required, specific values, or criteria specific to the macro.
* [Documentation](https://github.com/chris-swenson/sasmacros/wiki/Documentation): Notes on some of the macros regarding the reasons behind the process.
* Headers: Each macro contains a standard header section with metadata, including author, creation date, purpose, revisions, and arguments.
* [Feedback](https://docs.google.com/forms/d/e/1FAIpQLSeY7vQptoFP2baYQwYwG8alY1f4WL73K11d6iZ2lhOVlZqbAw/viewform): Feel free to send me feedback, comments, questions, or even macro revisions!

# Use Immediately

The following code will allow users to run a specified macro immediately in the current SAS session. The following examples use ObsMac. Replace "ObsMac" with the desired macro.

```
/* Download SiteMacros macro */
filename code url "http://goo.gl/j6QhS";
%include code / nosource;
filename code clear;
%SiteMacros(ObsMac);
```

To save a macro in an autocall library:
 
`%SiteMacros(ObsMac, type=save, lib=macros);`

Alternatively, to store a macro in a compiled macro catalog:
 
`%SiteMacros(ObsMac, type=store, lib=macros);`

# SAS Global Forum 2012 Attendees

I wrote two papers for the SAS Global Forum in 2012. Here are the links to the full papers as well as some details on how to use the code. Please visit [this page](https://github.com/chris-swenson/sasmacros/wiki/SAS-Global-Forum) for more information about the following papers:

* [An Advanced, Multi-Featured Macro Program for Reviewing Logs](http://support.sas.com/resources/papers/proceedings12/098-2012.pdf)
* [Standardized Macro Programs for Macro Variable Manipulation](http://support.sas.com/resources/papers/proceedings12/060-2012.pdf)