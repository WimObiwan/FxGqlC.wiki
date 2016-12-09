## ENLIST and ENLISTDISTINCT

`ENLIST` creates a string value containing the list of all string values in their original order.  
`ENLISTDISTINCT` creates a similar list, but the dupplicate values are removed, and the list is ordered.

### Examples

    SELECT [Winner], COUNT(*), ENLIST([Tournament])
        FROM ['SampleFiles/Tennis-ATP-2011.csv' -Heading=On]
        GROUP BY [Winner] ORDER BY 2 DESC
    -- Returns e.g. Beck K.   4   SA Tennis Open;SA Tennis Open;Wimbledon;Wimbledon

    SELECT [Winner], COUNT(*), ENLISTDISTINCT([Tournament])
        FROM ['SampleFiles/Tennis-ATP-2011.csv' -Heading=On]
        GROUP BY [Winner] ORDER BY 2 DESC
    -- Returns e.g. Beck K.   4   SA Tennis Open;Wimbledon

### Compatibility

Added in [*v2.5*](Release-notes#v250).

## PREFIX 

Aggregation function PREFIX returns the common prefix of all strings that are aggregated.

### Example

SELECT LEFT([Column1], 2), PREFIX([Column1])
FROM ['SampleFiles/AirportCodes.csv' -Format=csv]
GROUP BY LEFT([Column1], 2)
HAVING LEN(PREFIX([Column1])) > 2

### Compatibility

Added in [*v2.4*](Release-notes#v240).
