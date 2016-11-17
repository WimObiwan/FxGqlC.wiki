
## Description

Culture can be changed with the client command `!SET CULTURE <id>`  This is especially useful for numeric conversions (e.g. decimal point) and string comparison (e.g. case insensitive comparison of French characters).  The default culture is `invariant` which corresponds with an empty id.

## Examples
    -- Examples with FLOAT
    SELECT 19.5, convert(float, '19.5'), convert(float, '19,5') 
                -- Returns 19.5    19.5    195
    !SET CULTURE 'nl-BE'  -- or !SET CULTURE nl-BE
    SELECT 19.5 -- Returns 19,5 , since the GQL parser remains culture invariant,
                -- but the output is changed by the Flemish culture.
    SELECT convert(float, '19.5'), convert(float, '19,5') -- Returns 195    19,5
    !SET CULTURE 'en-GB'
    SELECT convert(float, '19.5'), convert(float, '19,5') -- Returns 19.5    195
    !SET CULTURE '' -- Restore invariant culture, which is the default
    SELECT convert(float, '19.5'), convert(float, '19,5') -- Returns 19.5    195
    -- Examples with STRING
    SELECT 'change' < 'dollar'  -- Returns True
    !SET CULTURE 'cs-CZ'
    SELECT 'change' < 'dollar'  -- Returns False
    !SET CULTURE 'en-GB'
    SELECT 'change' < 'dollar'  -- Returns True
    !SET CULTURE ''
    SELECT 'change' < 'dollar'  -- Returns True

## Compatibility

Added in [*v2.5*](New in v2.5).