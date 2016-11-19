
# General

Console commands have 2 dashes (`!`).  
Reason for the 2 dashes: there are 3 levels of commands:  
1. commands executed by the query interpreter
2. commands executed by the client.  These commands are prefixed with `!`.  
3. commands executed by the 'LineEditor'. These commands are prefixed with `!!`, and are only valid in prompt mode (not in files or from the command line).

# !! SHOWHISTORY

## Example

    !!SHOWHISTORY 

