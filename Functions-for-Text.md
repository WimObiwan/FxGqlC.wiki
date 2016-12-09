## LEN

Returns the length of a string.

### Example

    SELECT *, LEN([Column2]) FROM ['SampleFiles/AirportCodes.csv' -Format=csv]
        WHERE ([Column1] match 'Belgium')

### Compatibility

Added in [*v2.4*](Release-notes#v240).

## MATCHREGEX

Replace text in a string, based on a regular expression.   
When the regular expression doesn't match, the line is filtered/dropped, even when it was valid according to the WHERE-clause.  This new behavior makes it much more intuitive and convenient to write GQL queries that output lines formatted using regular expressions.  Old versions returned an empty string instead of filtering the line.

### Examples

    -- Return all Belgian phone numbers from in log file
    SELECT DISTINCT matchregex($line, '(0032\d{8,9})', '$1')
    -- In v2.2 or earlier, no need to add an extra filter:
    -- This is equivalent to the following query in v2.2:
    SELECT DISTINCT matchregex($line, '(0032\d{8,9})', '$1') 
        WHERE $line match  '(0032\d{8,9})'
    -- Count all lines grouped by Belgian phone number from a log file, 
    -- and show the number of lines that don't have a matching phone number.
    SELECT matchregex($line, '(0032\d{8,9})', '$1', 'n/a'), count(*) GROUP BY 1

### Compatibility

Updated in [*v2.3*](Release-notes#v230).

## PREFIX

Text function PREFIX to return the common prefix of two strings. 
An aggregation function PREFIX (with 1 argument) is also available (since [*v2.4*](Release-notes#v240)).

### Example

    SELECT PREFIX('0032478123456', '0032478654321')
        -- returns '0032478'

### Compatibility

Added in [*v2.5*](New in v2.5).

## STARTSWITH and ENDSWITH

Text functions that return true if the first argument starts (ends) with the second argument.

### Examples

    SELECT * FROM ['SampleFiles/AirportCodes.csv' -Format=csv] WHERE STARTSWITH([Column1], 'Z')
        -- Returns all rows where the first column starts with a 'Z'
    SELECT * FROM ['SampleFiles/AirportCodes.csv' -Format=csv] WHERE ENDSWITH([Column1], 'FRANCE')
        -- Returns all rows where the first column ends with 'FRANCE'

### Compatibility

Added in [*v2.5*](New in v2.5).
