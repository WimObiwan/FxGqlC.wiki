# New features

* New Datatype: [DATETIME](Datatypes#datetime)
* New Functions for Datetime: [DATEADD](Functions-for-Datetime#dateadd), [DATEDIFF](Functions-for-Datetime#datediff) and [DATEPART](Functions-for-Datetime#datepart)
* New Functions for Datetime: [GETDATE and GETUTCDATE](Functions-for-Datetime#getdate-and-getutcdate)
* New Client command [!EXECUTE](Client-commands#execute)
* New Console command [!!SHOWHISTORY](Console-commands#-showhistory)

# Changes

* Improved the history logic in prompt mode:
  * The history has been extended from 10 to 50 lines, and some annoying bugs have been solved.
  * The history is preserved when restarting FxGqlC.
