* `LAG`
  Very useful to get (part of) a previous row.  A common practise is to correlate the start and end of actions in a log file, e.g. to determine excessive delays.

  For example: (log.txt)

      12:17:56 BEGIN
      12:18:12 END
      12:24:19 BEGIN
      12:24:26 END

  GQL query:

      SELECT LAG([Column1]), [Column1], [Column2] FROM ['log.txt' -columndelimiter=' ']

  GQL output:

                12:17:56  BEGIN
      12:17:56  12:18:12  END
      12:18:12  12:24:19  BEGIN
      12:24:19  12:24:26  END

  GQL query:

      SELECT [Time1], [Time2], datediff(s, [Time1], [Time2]) 
        FROM 
          (
          SELECT LAG([Column1]) [Time1], [Column1] [Time2], [Column2] [Type] 
            FROM ['log.txt' -columndelimiter=' ']) 
          )
        WHERE [Column2] = 'END'

  GQL output:

      12:17:56  12:18:12  16
      12:24:19  12:24:26  7
