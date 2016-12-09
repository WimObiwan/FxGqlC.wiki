# !ALIAS and @ALIAS

Define a new alias, or update an existing one:

    !ALIAS <alias> <command>

Use an alias:

    @<alias>

The command can be parameterized by using the placeholders `$1`, `$2`, `$3`, ... in de `<command>` definition.  They will be replaced by the parameter used to call the alias (or an empty string if the parameter wasn't present).

Default values for the parameters can be defined by using the syntax: `$(1, <defaultvalue>)`.  In this case, `<defaultvalue>` will be used instead of an empty string when the parameter is not present.

## Examples

    -- Define the alias
    !ALIAS dir select [Name], [Length], [LastWriteTime], [Attributes] from ['*.*' -provider='directory'] 
    -- Use the alias
    @DIR 
    
    -- Or, with a parameter
    !ALIAS dir select [Name], [Length], [LastWriteTime], [Attributes] from ['$1' -provider='directory'] 
    @DIR *.LOG 
    @DIR -- gives an error since file '' was not found.
    
    -- Parameter with default value
    !ALIAS dir select [Name], [Length], [LastWriteTime], [Attributes] from ['$(1,*.*)' -provider='directory']
    @DIR *.LOG
    @DIR -- same as @DIR *.*

## Compatibility

Added in [*v2.3*](Release-notes#v230).

# !EXECUTE

Execution of a GQL file from within prompt mode:
You can call another file from a file, but a maximum depth of 16 has been implemented to prevent infinite loops and stack overflows.

## Example

    !EXECUTE ['gqlfile.gql']

## Compatibility

Added in [*v2.3*](Release-notes#v230).

# !SET AUTOSIZE and !SET AUTOSIZEROWS

When `AUTOSIZE` is set to `ON`, the output rows are formatted in columns of fixed width.  This causes the output processor to buffer all rows to determine the maximum width of all columns.

When returning many rows, buffering all the rows can use a lot of memory.  For this, determining the maximum width can be limited to a specific number of rows by using the command `SET AUTOSIZEROWS`. 

## Examples

    -- Format output in fixed column width table rows:
    !SET AUTOSIZE ON
    -- To turn off the autosize feature, you can use:
    !SET AUTOSIZE OFF  -- =default
    
    -- Limit buffering to 10 rows 
    !SET AUTOSIZEROWS 10  -- Only used when AUTOSIZE is ON.
    -- Truncated columns are indicated by a tilde as last character.
    -- !SET AUTOSIZEROWS -1   -- =buffer all rows, default

## Compatibility

Added in [*v2.3*](Release-notes#v230).

# !SET CASEINSENSITIVE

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

Added in [*v2.5*](Release-notes#v250).

# !SET COLUMNDELIMITER

Custom column delimiter.

## Examples

    !SET COLUMNDELIMITER ' '
    !SET COLUMNDELIMITER '\t'    --Tab character, the delimiter text is unescaped using the regular expression rules.

## Compatibility

Added in [*v2.3*](Release-notes#v230).

# !SET CULTURE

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

Added in [*v2.5*](Release-notes#v250).