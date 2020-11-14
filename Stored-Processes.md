These macro programs are essentially long, complex, stored processes that enable to the user to efficiently re-use programs without copying-and-pasting the code, which would cause issues when one version is changed but not another. These macro programs are more typical of what is found online and in-house.

* [CheckLog](https://github.com/chris-swenson/sasmacros/blob/master/checklog.sas)
  * Check logs for issues. See the CheckLog page for more information: [CheckLog Introduction](https://github.com/chris-swenson/sasmacros/wiki/CheckLog-Introduction)
* [CompressDS](https://github.com/chris-swenson/sasmacros/blob/master/compressds.sas)
  * Compress a data set using either the DATA step or PROC DATASETS.
* [CopyData](https://github.com/chris-swenson/sasmacros/blob/master/copydata.sas)
  * Copy data from one library to another, with various additional options.
* [CopyFile](https://github.com/chris-swenson/sasmacros/blob/master/copyfile.sas)
  * Copy a file using an operating system command.
* [DirList](https://github.com/chris-swenson/sasmacros/blob/master/dirlist.sas)
  * Generate a data set that contains a listing of the files in a directory, optionally including subdirectories and filtering for a specific extension.
  * For *nix (Linux, Unix, etc), see the LsList macro program below.
* [DropTable](https://github.com/chris-swenson/sasmacros/blob/master/droptable.sas)
  * Check if a table exists and then delete it. Avoids generating an issue in the log if the data set is already gone.
* [Email](https://github.com/chris-swenson/sasmacros/blob/master/email.sas)
  * Output an email with various options, including attachments.
* [LsList](https://github.com/chris-swenson/sasmacros/blob/master/lslist.sas)
  * Obtain a listing of files in a directory, including subdirectories if specified.
  * For Windows, see DirList above.
* [NapTime](https://github.com/chris-swenson/sasmacros/blob/master/naptime.sas)
  * Put SAS to sleep for a specified period of time. Useful when scheduled tasks are not available.
* [NoLabel](https://github.com/chris-swenson/sasmacros/blob/master/nolabel.sas)
  * Remove labels from a data set.
* [NumberName](https://github.com/chris-swenson/sasmacros/blob/master/numbername.sas)
  * Output a new variable that contains the names of numbers instead of the number. For example, if the source variable contains 1000, the output variable would be "One thousand".
* [RandomSet](https://github.com/chris-swenson/sasmacros/blob/master/randomset.sas)
  * Generate a random set of data based on one of two processing options. Type 2 is generally faster for large data sets. The RAND function is used to select observations.
* [RenameVars](https://github.com/chris-swenson/sasmacros/blob/master/renamevars.sas)
  * Rename variables in a data set based on a mapping data set that contains source and target names.
* [Reorder](https://github.com/chris-swenson/sasmacros/blob/master/reorder.sas)
  * Change the order of variables in a data set based on a list or an example data set.
* [SearchCode](https://github.com/chris-swenson/sasmacros/blob/master/searchcode.sas)
  * Search SAS code for a term or a regular expression. Useful when SAS code is not indexed by the operating system or to generate a data set that contains a list of code for various purposes (e.g. batch code revisions).
* [SelectStat](https://github.com/chris-swenson/sasmacros/blob/master/selectstat.sas)
  * Select records that match a specific statistic (usually MIN or MAX of a variable). Useful for processing some duplicate observations; for example, to select the most recent date for a set of records for a person (MAX).
  * Two other macro programs are simple masks of this program: [SelectMin](https://github.com/chris-swenson/sasmacros/blob/master/selectmin.sas) and [SelectMax](https://github.com/chris-swenson/sasmacros/blob/master/selectmax.sas). SelectMin runs SelectStat with stat=MIN and SelectMax runs SelectStat with stat=MAX.
* [TeaTimer](https://github.com/chris-swenson/sasmacros/blob/master/teatimer.sas)
  * Put SAS to sleep to time tea steeping. Useful when the user can't install software.
* [TextExport](https://github.com/chris-swenson/sasmacros/blob/master/textexport.sas)
  * Export a data set as a text file. Uses PROC EXPORT and tab as a delimiter.
* [TextID](https://github.com/chris-swenson/sasmacros/blob/master/textid.sas)
  * Creates an ID for a text field that will be the same whenever it's run. Useful when an ID is needed (especially for categorical variables), the source does not have an ID, and the ID needs to be the same each time it is generated. The process converts each character into its binary representation, converts the binary number to decimal, then sums up each decimal representation of the characters. Note that this process is therefore case sensitive, and two IDs will be generated for slightly different values (e.g., "Commercial" and "commercial" will have different IDs).
* [TransMerge](https://github.com/chris-swenson/sasmacros/blob/master/transmerge.sas)
  * Transpose and re-merge all columns in a data set. The output column names will be the original followed by the ID variable, then any specified suffix.
* [ViewLib](https://github.com/chris-swenson/sasmacros/blob/master/viewlib.sas)
  * Generates a series of views based on a library, output to a new library (thus, "ViewLib"). This can be useful when renaming data sets or variables in a library without changing the source library.
* [XDLM](https://github.com/chris-swenson/sasmacros/blob/master/xdlm.sas)
  * Import a file without delimiting it (i.e., with only one column). Useful when importing a file that has only one "thing" in it, for example, the SAS log, which consists of only text.