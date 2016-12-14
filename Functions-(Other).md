
## Stateful function LAG

This is one of the most interesting features, not present in any grep-style tool. While processing a row, you can use (a part of) a previous row in the output or a formula.  A common practise is to correlate the start and end of actions in a log file, e.g. to determine excessive delays.

Similar to [T-SQL LAG Function](https://msdn.microsoft.com/en-us/library/hh231256.aspx).

### Syntax

    LAG ( expression [ , offset [ , default ] ] )

 * `expression`  
   The expression to take from a previous row
 * `offset`  
   The number of rows to go back.  This number must be possitive.  Zero means the current row.  
   Optional, default value: 1.
 * `default` (optional)  
   The value to use when the previous row is unavailable.  
   Optional, default value: datatype-dependent.

### Examples

#### Original file

    12:17:56 BEGIN
    12:18:12 END
    12:24:19 BEGIN
    12:24:26 END

#### Example 1

    SELECT LAG([Column1]), [Column1], [Column2] FROM ['log.txt' -columndelimiter=' ']

##### Output

              12:17:56  BEGIN
    12:17:56  12:18:12  END
    12:18:12  12:24:19  BEGIN
    12:24:19  12:24:26  END

#### Example 2

    SELECT [Time1], [Time2], datediff(s, [Time1], [Time2]) 
      FROM 
        (
        SELECT LAG([Column1]) [Time1], [Column1] [Time2], [Column2] [Type] 
          FROM ['log.txt' -columndelimiter=' ']) 
        )
      WHERE [Column2] = 'END'

##### Output

    12:17:56  12:18:12  16
    12:24:19  12:24:26  7

### Limitations

* The order is always the original order of the file.
* You cannot find a previous value using a condition (such as a *correlation ID*).  This feature is on the roadmap ([issue #50](../../issues/50)). 

### Compatibility

Added in [*v2.6.0*](Release-notes#v260).