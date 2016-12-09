
## BOTTOM-clause

BOTTOM-clause to only return the last few lines.
This can be a very heavy operation:
1. All input needs to be scanned (once), and 
2. the last 25 (in this case) records are kept in memory during the scan.  So if the BOTTOM-value is very big, a large amount of memory will be used.

### Example

    SELECT BOTTOM 25 * FROM [AirportCodes.csv]

### Compatibility

Added in [*v2.4*](Release-notes#v240).
