* `-help` or `-h`  
  Show simple help about startup options.
* `-license`  
  Shows license information.
* `-prompt` or `-p`  
  Run in prompt mode. You can enter GQL commands after the prompt, and they are executed when pressing enter. To leave the FxGqlC prompt mode, enter the command 'exit'. 
  This is probably the way you want to use FxGqlC.
* `-command <command>` or `-c <command>`  
  Run a single command (usefull when running FxGqlC in scripts).
* `-gqlfile <file>`  
  Run the GQL commands that are included in a text file.
* `-logfile <file>` [*v2.0+*](New in v2.0)  
  Output all commands and query output to a file.  This can be useful to have a reference ("logbook") of all statements that have been executed, including the results.  
  Since [*v2.3*](Release-notes#v230): This option is by default enabled with logfile 'log.gql'.  The filename can be overridden using the `-logfile <file>` option.  When no file is specified, the logfile generation is disabled.
* `-autoexec <file>` [*v2.2+*](Release-notes#v220)  
  A startup script file is automatically executed when FxGqlC.exe is started in command mode (`-c`, `-command`), in file mode (`-gqlfile`) or in prompt mode (`-p`, `-prompt`).  This can be useful to create regularly used views or variables, or to execute any comand such as `USE` or `SET` to setup your environment.  The startup script file path can be configured using the startup option `-autoexec <filename>`. When the startup option `-autoexec` is not present, the default startup script file `autoexec.gql` is searched, first in the current directory and then in the directory where `FxGqlC.exe` is located.  