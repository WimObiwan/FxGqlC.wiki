
## Description

## FROM options

### -COLUMNDELIMITERREGEX

Option -COLUMNDELIMITERREGEX, for easier parsing of (e.g. formatted) tables, for which the delimiter can be specified with a regular expression.

#### Example 

    Time    Host1    Ntp  Host2     RTT1    RTT2     Drift1    Drift2     Drift
    =====   =====    ===  =====     ====    ====     ======    ======     =====
    15:12  32.431 36.243 32.494   62.342  62.500  +3811.875 -3749.375 -3780.704
    15:12  33.447 37.239 33.494   56.181  46.875  +3792.250 -3745.375 -3764.159
    15:12  34.447 38.238 34.494   52.744  46.875  +3791.250 -3744.375 -3764.878
    15:12  35.447 39.238 35.494   53.776  46.875  +3791.250 -3744.375 -3764.362
    15:12  36.447 40.238 36.494   55.786  46.875  +3791.250 -3744.375 -3763.357
    15:12  37.447 41.245 37.509   66.777  62.500  +3798.250 -3735.750 -3764.861

The delimiter between the columns is just whitespace (1 or more characters), so the regular expression `\s+` can be used as delimiter. This table can now easily be queried:

    !SET HEADING ONWITHRULE
    SELECT top 5 [Time], avg(convert(float, [Drift])) [AvgDrift]
    FROM ['SampleFiles/ntp.7z' -columndelimiterregex='\s+' -heading=onwithrule]
    GROUP BY 1

##### Output

    Time    AvgDrift
    ====    ========
    15:12   -3765.03921428571
    15:13   -3765.73263333333
    15:14   -3767.40576271187
    15:15   -3768.64455932203
    15:16   -3767.9026779661

#### Compatibility

Added in [*v2.5*](New in v2.5).
