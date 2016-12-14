Note:
> This page will be moved to [GitHub Releases](https://github.com/WimObiwan/FxGqlC/releases) in the future.

# v2.6.0

* New [Functions (Other)](Functions (Other)): [Stateful function LAG](Functions-(Other)#stateful-function-lag)

#### Changes

* The auto-updating has been removed.  We decided that upgrading is the responsibility of a package manager.  E.g. on Windows, upgrade/install by running `choco upgrade fxgqlc`.  We plan ([#52](https://github.com/WimObiwan/FxGqlC/issues/52)) to re-add an automatic check to warn the user about an outdated version (now based on the GitHub ecosystem).

# v2.5.0

* New Datatype: [FLOAT](Datatypes#float)
* New SELECT FROM-clause option [-COLUMNDELIMITERREGEX](SELECT-FROM-clause#-columndelimiterregex)
* New Functions for Aggregation [ENLIST and ENLISTDISTINCT](Functions-for-Aggregation#enlist-and-enlistdistinct)
* New Functions for Conversion [TOSTRINGRADIX and FROMSTRINGRADIX](Functions-for-Conversion#tostringradix-and-fromstringradix)
* New Functions for Text [STARTSWITH and ENDSWITH](Functions-for-Text#startswith-and-endswith)
* New Function for Text [PREFIX](Functions-for-Text#prefix)
* New Client command [!SET CASEINSENSITIVE](Client-commands#set-caseinsensitive)
* New Client command [!SET CULTURE](Client-commands#set-culture)
* FxGqlC is now an approved [Chocolatey package](https://chocolatey.org/packages/fxgqlc)  
  Installation on Windows `choco install fxgqlc`

# v2.4.0

* New Function for Aggregation [PREFIX](Functions-for-Aggregation#prefix)
* New SELECT [BOTTOM-clause](SELECT-TOP-BOTTOM-clause#bottom-clause)
* New SELECT FROM-clause option [-FORMAT=csv](SELECT-FROM-clause#-formatcsv)
* New SELECT construct [UNION](SELECT-UNION)
* Added support for WARNINGs, to continue execution when a minor error occures.  These warnings are shown at the end of the execution of a query (batch).  They are not shown in the middle of the output.
* Added support for INTEGER [multipliers](Datatypes#multipliers).

#### Breaking changes

* From now on, statements in a batch of GQL-statements must always be separated by a semicolon (`;`).  Previously, a semicolon was optional, and the parser was able to unambiguously detect the several statements.  Since the introduction of the `UNION` construct, this is grammatically no longer possible.
* Changed the precedence of MATCH and LIKE.  Now, they take higher precedence than NOT/AND/OR.  
  This makes the use of parantheses unnecessary in many situations:  

      SELECT * FROM ['SampleFiles/AirportCodes.csv' -Format=csv]
          WHERE [Column1] match 'Belgium' OR [Column1] match 'Netherlands'

  This resulted in a syntax error on previous versions.  Parentheses were necessary:  

      SELECT * FROM ['SampleFiles/AirportCodes.csv' -Format=csv]
          WHERE ([Column1] match 'Belgium') OR ([Column1] match 'Netherlands')

# v2.3.0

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

#### Changes

* Improved the history logic in prompt mode:
  * The history has been extended from 10 to 50 lines, and some annoying bugs have been solved.
  * The history is preserved when restarting FxGqlC.
* The `-logfile` is by default enabled, with the default file name `log.gql`.  
  To override the filename, execute FxGqlC with the option `-logfile <file>`, or use the option `-logfile` without filename to disable the logfile.  
  When you change the current directory with the USE statement, the logfile follows the current directory (unless the logfile was specified with an absolute path).
* Graphically select files, and insert them into the command line interface.  
Press `Ctrl-O` to show the file selection dialog.  After selecting a file (or multiple files), the file is added to the console window input, e.g.  `['filename']`.  The filename is transformed to be relative to the current directory.

# v2.2.0

* New Statement: [DECLARE and SET]](DECLARE-and-SET-Statements)
* New Statement: [USE](USE-Statements)
* New System Variable: [$FULLFILENAME](System-Variables#fullfilename)

#### Changes

* Changed meaning of System Variable [$FILENAME](System-Variables#filename).  Before v2.2, the full filename was returned (same behavior as current system variable $FULLFILENAME)

