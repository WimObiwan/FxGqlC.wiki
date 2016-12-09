
Added support for variables.  Setting variables in select output (e.g. select )is not yet support

### Examples

    DECLARE @var string
    SET @var = 'US' + ' ' + 'Open'
    SELECT [Winner] 
      FROM ['Tennis-ATP-2011.csv' -heading=on]
      WHERE [Tournament] = @var AND [Round] = 'The Final'

### Compatibility

Added in [*v2.2*](Release-notes#v220).