## New features

* New SELECT FROM-clause option [-FORMAT=csv](SELECT-FROM-clause#-formatcsv)
* New SELECT construct [UNION](SELECT-UNION)

## Braking changes

* From now on, statements in a batch of GQL-statements must always be separated by a semicolon (`;`).  Previously, a semicolon was optional, and the parser was able to unambiguously detect the several statements.  Since the introduction of the `UNION` construct, this is grammatically no longer possible.