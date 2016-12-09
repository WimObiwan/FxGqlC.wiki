## DATEADD

### Examples

    SELECT dateadd(day, 10, '2012-07-03')
    -- returns 2012-07-13

### Compatibility

Added in [*v2.3*](Release-notes#v230).

## DATEDIFF

### Examples

    SELECT datediff(day, '2012-07-03', '2012-07-13')
    -- returns 10
    SELECT datediff(day, '2012-07-12 23:59', '2012-07-13 00:00')  
    -- returns 1, the number of day-boundaries crossed (as in T-SQL)
    SELECT datediff(day, '2012-07-13 23:59', '2012-07-13 00:00')  
    -- returns 0
    SELECT datediff(day, '2012-07-14 23:59', '2012-07-13 00:00')  
    -- returns -1

### Compatibility

Added in [*v2.3*](Release-notes#v230).

## DATEPART

### Examples

    SELECT datepart(day, '2012-07-13') -- returns 13
    --  valid datepart values are: (with examples for '2012-07-12 23:59:50.1234567')
    --    year,        yy, yyyy :   2012
    --    quarter,     qq, q    :         3  (1 ... 4)
    --    month,       mm, m    :         7  (1 ... 12)
    --    dayofyear,   dy, y    :       194  (1 ... 366) 
    --    day,         dd, d    :        12  (1 ... 31)
    --    weekday,     dw, w    :         5  (1 = Sunday ... 7 = Saturday)
    --    hour,        hh, h    :        23  (0 ... 23)
    --    minute,      mi, n    :        59  (0 ... 59)
    --    second,      ss, s    :        50  (0 ... 59)
    --    millisecond, ms       :       123  (0 ... 999)
    --    microsecond, mcs      :    123456  (0 ... 999999)
    --    nanosecond,  ns       : 123456700  (0 ... 999999900)

### Compatibility

Added in [*v2.3*](Release-notes#v230).

## GETDATE and GETUTCDATE

### Examples

    SELECT getdate(), getutcdate() 
    -- returns current DateTime in local and UTC/GMT time

### Compatibility

Added in [*v2.3*](Release-notes#v230).

