## LEN

Returns the length of a string.

### Example

    SELECT *, LEN([Column2]) FROM ['SampleFiles/AirportCodes.csv' -Format=csv]
        WHERE ([Column1] match 'Belgium')

### Compatibility

Added in [*v2.4*](New in v2.4).

## PREFIX

Text function PREFIX to return the common prefix of two strings. 
An aggregation function PREFIX (with 1 argument) is also available (since [*v2.4*](New in v2.4)).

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
