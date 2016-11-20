
# Fix pending bugs:

* [non-reproduced] Incorrect position when parsing error occurs.
      select 1 # 2
      select func(17, 19)

# Planned features:

https://github.com/WimObiwan/FxGqlC/issues?labels=enhancement 

# Ideas:

* Optimizer:
  * calculate expression cost  
  * expression can become constant by optimizing:  
    e.g. x * y = const if x is const and y = const  
    but 0 * x optimizes to 0 which is const regardless of x  
    eliminate constant expressions, and reorder expressions to find such constant expressions  
    e.g. 10*10*x ==> 100*x, 10 * x * 10 ==> 100 * x  
    10 * x / 2 ==> nothing, 10 * x / 2.0 ==> 5.0 * x  
    TRUE or x ==> TRUE, FALSE and x ==> FALSE, ...  
    x or x ==> x, x and x ==> x  
  * Implementation: find a way to compare expressions  
    calculate expression "hash" to find identical expressions  
    take context into account  
    e.g. string comparison: col = 'aaa' should have same hash as col = 'AAA' when case insensitive  
  * eliminate calculation of duplicate expressions in same "clause"  
  * eliminate calculation of duplicate expressions in different "clauses"  
    e.g. same expression in output and WHERE clause  
  * replace regular expression by faster expression whenever possible  
    match --> contains, startswith  
    regular expression reuse when only replace parameter differs in matchregex  
  * optimize boolean expressions using boolean factorisation:  
    (x AND (y OR z)) OR ((NOT x) AND (NOT y) AND z ==> (x AND y) OR ((NOT y) AND z)  
    http://staff.science.uva.nl/~jesshope/web-site-08123/Downloads/minimising-boolean-eqns.pdf  
    http://en.wikipedia.org/wiki/Quine%E2%80%93McCluskey_algorithm  
    http://en.wikipedia.org/wiki/Minilog#Minilog - "Espresso" algorithm  
  * reorder AND, OR expressions to evaluate only part of the expression  
    based on expression cost and true/false probability?  
    * "Optimizing Boolean Expressions in Object Bases" (Alfons Kemper Guido Moerkotte Michael Steinbrunn)  
      http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.103.269  
    * "Efﬁciently Evaluating Complex Boolean Expressions" (Marcus Fontoura Suhas Sadanandan Jayavel Shanmugasundaram Sergei Vassilvitski Erik Vee Srihari Venkatesan Jason Zien Yahoo! Research, 701 First Ave., Sunnyvale, CA 94089)  
      http://theory.stanford.edu/~sergei/papers/sigmod10-index.pdf  
  * subquery optimizations:  
    * http://www.necessaryandsufficient.net/2010/02/join-algorithms-illustrated/  
    * select [x] from (select [x], [y] from [...] where [z] = ...)  
      ==>  select [x] from [...] where [z] = ... and [y] = ...  
    * select [x] from (select [x], [y] from [...] where [z] = ...) where [y] = ...  
      ==>  select [x] from (select [x], [y] from [...] where [z] = ... and [y] = ...)  
    * select [x], (select [y] from [...] [t_inner] where [t_inner].[a] = 'aaa' and [t_inner].[b] = [t_outer].[x]) from [...] [t_outer]  
      subquery can first be executed as  select [y] from [...] [t_inner] where [t_inner].[a] = 'aaa' /*and [t_inner].[b] = [t_outer].[x]*/, and cached.  
      Implemented as IsLocal() beside IsConstant() ?  
  * parallel execution of certain logic
  * query cache
  * ORDER:
    * Constant Expression reordering
    * Resolve constant expressions
    * Where propagation to subquery inside FROM-clause
* Bash script as bootstrap to launch fxgqlc.exe with autocompletion support.  
  http://tldp.org/LDP/abs/html/tabexpansion.html
* PowerShell script as bootstrap to launch fxgqlc.exe with autocompletion support.
* Auto-complete syntax in prompt mode  
  http://www.antlr.org/wiki/pages/viewpage.action?pageId=11567208
* Auto-complete filenames in prompt mode
* Automatically store last output (-s?) in temp(?) tables. (cfr. "Query cache")
* Parameterized view
  CREATE VIEW MyLogFormat(@file string) AS SELECT left($line, 10) col1 FROM [@file]
  SELECT * FROM MyLogFormat('*.log') WHERE col1 = 'test'
* Graphical user interface and/or integration in other tools  
  Maybe as a monodevelop add-in:  
  http://monodevelop.com/Developers/Articles#Writing_Add-ins  
  http://monodevelop.com/Developers/Articles/Language_Addins  
  http://lists.ximian.com/pipermail/monodevelop-list/2009-September/010360.html  
  https://github.com/techtalk/SpecFlow/tree/master/IdeIntegration/MonoDevelopIntegration  
* "Views" or "table functions" that define columns on files that are regularly used
* Streaming mode ("tail")
* Profile FxGqlC to find performance bottlenecks.
* Further integration with Microsoft Windows PowerShell: return FxGqlC output as PowerShell pipeline

# Refactorings:

* Use dictionary[functionName][parameters] containing function pointers.
* When func(x, y) is used, generate a different error message  
  when func is a valid function, but doesn’t have to parameters  
  when func is not a valid function
* Don't store query execution state (such as "Record") in Provider objects.