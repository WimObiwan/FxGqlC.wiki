## TOSTRINGRADIX and FROMSTRINGRADIX

Functions `TOSTRINGRADIX` and `FROMSTRINGRADIX` can be used for integer to string conversion (or back) while specifying the radix of the number.  This is useful for displaying numbers in e.g. hexadecimal format.  The radix must be 2, 8, 10 or 16.

### Examples

    SELECT TOSTRINGRADIX(1024, 2), TOSTRINGRADIX(1024, 8), 
        TOSTRINGRADIX(1024, 10), TOSTRINGRADIX(1024, 16)
        -- Returns 10000000000     2000    1024    400
    SELECT TOSTRINGRADIX(1024, 2, 8), TOSTRINGRADIX(1024, 8, 8), 
        TOSTRINGRADIX(1024, 10, 8), TOSTRINGRADIX(1024, 16, 8)
        -- Returns 10000000000     00002000    00001024    00000400
    SELECT FROMSTRINGRADIX('1024', 10), FROMSTRINGRADIX('400', 16), 
        FROMSTRINGRADIX('2000', 8), FROMSTRINGRADIX('00400', 16), 
        FROMSTRINGRADIX('002000', 8)
        -- Returns 1024    1024    1024    1024    1024

### Compatibility

Added in [*v2.5*](Release-notes#v250).
