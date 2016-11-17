## Description

Case sensitivity can now be changed with the client command `!SET CASESENCASEINSENSITIVE ON/OFF`.  (Remember that client commands are always prefixed with an exclamation mark.)  
The default is case insensitive. This setting only affects the string comparisons, string conversions, ...  The GQL parser remains case insensitive, even when the setting `!SET CASESENCASEINSENSITIVE OFF` is specified.

## Examples

    SELECT 'test' = 'TEST'
        -- Returns True, because case insensitive is the default
    !SET CASEINSENSITIVE OFF
    SELECT 'test' = 'TEST'
        -- Returns False, since the case differs
    select 'test' = 'TEST'
        -- Doesn't give an error, since the GQL syntax remains case insensitive
    !SET CASEINSENSITIVE ON
    SELECT 'test' = 'TEST'
        -- Returns True

## Compatibility

Added in [*v2.5*](New in v2.5).
