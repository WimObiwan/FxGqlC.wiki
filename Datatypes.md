## DATETIME

### Compatibility

Added in [*v2.3*](Release-notes#v230).

## FLOAT

This this datatype is represented internally by the .net type `Double`,  so the range is: ±5.0 × 10<sup>-324</sup> to ±1.7 × 10<sup>308</sup>, with a numerical precision of 15-16 digits.  When `INTEGER` and `FLOAT` are used in one expression, the `INTEGER` is automatically converted to a `FLOAT`, as in many programming languages.

### Example

    SELECT 19.5, 18+1.5, CONVERT(FLOAT, '19.5')
        -- Returns:  19.5  19.5  19.5

### Compatibility

Added in [*v2.5*](Release-notes#v250).

## INTEGER

### Multipliers

In all places where an integer value can be used, you can use a multiplier similar to the ISO (metric) prefix, to make the number more readable.
Valid ISO prefixes are: k (kilo), M (Mega), G (Giga), T (Terra), P (Peta) and E (Exa)

    SELECT TOP 10k * FROM [AirportCodes.csv]   -- selects the top 10000 records
    SELECT 10k + 55   -- outputs the value 10055

#### Compatibility

Added in [*v2.4*](Release-notes#v240).
