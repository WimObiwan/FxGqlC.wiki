## FLOAT

This this datatype is represented internally by the .net type `Double`,  so the range is: ±5.0 × 10<sup>-324</sup> to ±1.7 × 10<sup>308</sup>, with a numerical precision of 15-16 digits.  When `INTEGER` and `FLOAT` are used in one expression, the `INTEGER` is automatically converted to a `FLOAT`, as in many programming languages.

### Example

    SELECT 19.5, 18+1.5, CONVERT(FLOAT, '19.5')
        -- Returns:  19.5  19.5  19.5

### Compatibility

Added in [*v2.5*](New in v2.5).
