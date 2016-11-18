## New features

* New Function for Aggregation [PREFIX](Functions-for-Aggregation#prefix)
* New SELECT [BOTTOM-clause](SELECT-TOP-BOTTOM-clause#bottom-clause)
* New SELECT FROM-clause option [-FORMAT=csv](SELECT-FROM-clause#-formatcsv)
* New SELECT construct [UNION](SELECT-UNION)
* Added support for WARNINGs, to continue execution when a minor error occures.  These warnings are shown at the end of the execution of a query (batch).  They are not shown in the middle of the output.
* Added support for INTEGER [multipliers](Datatypes#multipliers).

## Braking changes

* From now on, statements in a batch of GQL-statements must always be separated by a semicolon (`;`).  Previously, a semicolon was optional, and the parser was able to unambiguously detect the several statements.  Since the introduction of the `UNION` construct, this is grammatically no longer possible.
* Changed the precedence of MATCH and LIKE.  Now, they take higher precedence than NOT/AND/OR.  
  This makes the use of parantheses unnecessary in many situations:  

      SELECT * FROM ['SampleFiles/AirportCodes.csv' -Format=csv]
          WHERE [Column1] match 'Belgium' OR [Column1] match 'Netherlands'

  This resulted in a syntax error on previous versions.  Parentheses were necessary:  

      SELECT * FROM ['SampleFiles/AirportCodes.csv' -Format=csv]
          WHERE ([Column1] match 'Belgium') OR ([Column1] match 'Netherlands')
