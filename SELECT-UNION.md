
Support for SELECT query constructions with UNION, to concatenate the results

### Example

SELECT * FROM ['SampleFiles/AirportCodes.csv' -Format=csv] WHERE [Column1] match 'Belgium'
UNION
SELECT * FROM ['SampleFiles/AirportCodes.csv' -Format=csv] WHERE [Column1] match 'Netherlands' 
ORDER BY 1

### Remarks

Be aware that, as with *T-SQL*: 
* Any UNION-member can be a SELECT-statement or a subquery.  A subquery is a regular SELECT-instruction between parentheses in which all SELECT-statement features are allowed except the INTO-clause.  So the subquery can contain an ORDER BY-clause or GROUP BY-clause.  Subqueries are also used in FROM-clauses or as an expression (if they return 1 record with 1 column)
* If the first UNION-member is a SELECT-statement (not a subquery), it may contain an INTO-clause.  In this case, the output of the complete UNION result is stored in the INTO-clause filename.  INTO-clauses in the other UNION-members are not allowed.  This wouldn't make sense anyway.
* The SELECT-statements (not subquery) of the UNION-members cannot contain an ORDER BY clause.  However, an ORDER BY clause can be put after the last UNION-member (regardless if it was a SELECT-statement or subquery), in which case the complete UNION result is ordered.  When a UNION-member is a subquery, it can contain an ORDER BY clause.

#### Compatibility

Added in [*v2.4*](Release-notes#v240).
