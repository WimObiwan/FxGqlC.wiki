# New features

* New Datatype: [DATETIME](Datatypes#datetime)
* Updated SELECT FROM-clause option [-FILEORDER](SELECT-FROM-clause#-fileorder)
* New SELECT FROM-clause option [-PROVIDER='data'](SELECT-FROM-clause#-providerdata)
* New SELECT FROM-clause option [-PROVIDER='directory'](SELECT-FROM-clause#-providerdirectory)
* New Functions for Datetime: [DATEADD](Functions-for-Datetime#dateadd), [DATEDIFF](Functions-for-Datetime#datediff) and [DATEPART](Functions-for-Datetime#datepart)
* New Functions for Datetime: [GETDATE and GETUTCDATE](Functions-for-Datetime#getdate-and-getutcdate)
* Updated Function for Text: [MATCHREGEX](Functions-for-Text#matchregex)  
  A MATCHREGEX function no automatically filters lines.  To get the old behaviour, add `''` as fourth parameter.
* New Client commands [!ALIAS and @ALIAS](Client-commands#alias-and-alias)
* New Client command [!EXECUTE](Client-commands#execute)
* New Client command [!SET AUTOSIZE and !SET AUTOSIZEROWS](Client-commands#set-autosize-and-set-autosizerows)
* New Client command [!SET COLUMNDELIMITER](Client-commands#set-columndelimiter)
* New Console command [!!SHOWHISTORY](Console-commands#-showhistory)

# Changes

* Improved the history logic in prompt mode:
  * The history has been extended from 10 to 50 lines, and some annoying bugs have been solved.
  * The history is preserved when restarting FxGqlC.
* The `-logfile` is by default enabled, with the default file name `log.gql`.  
  To override the filename, execute FxGqlC with the option `-logfile <file>`, or use the option `-logfile` without filename to disable the logfile.  
  When you change the current directory with the USE statement, the logfile follows the current directory (unless the logfile was specified with an absolute path).
* Graphically select files, and insert them into the command line interface.  
Press `Ctrl-O` to show the file selection dialog.  After selecting a file (or multiple files), the file is added to the console window input, e.g.  `['filename']`.  The filename is transformed to be relative to the current directory.