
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

Added in [*v2.5*](Release-notes#v250).

### -FILEORDER

Order files based on modification date.  Possible fileorder values are now:

#### Examples

    select * from ['*.csv' -fileorder='filenameasc'] -- v2.3
    select * from ['*.csv' -fileorder='filenamedesc'] -- v2.3
    select * from ['*.csv' -fileorder='asc'] -- v2.2, same as 'filenameasc'
    select * from ['*.csv' -fileorder='desc'] -- v2.2, same as 'filenamedesc'
    select * from ['*.csv' -fileorder='modificationtimeasc'] -- v2.3
    select * from ['*.csv' -fileorder='modificationtimedesc'] -- v2.3

#### Compatibility

Added in [*v2.2*](Release-notes#v220) and updated in [*v2.3*](Release-notes#v230).

### -FORMAT=csv

Support for CSV files. The lines are automatically split into columns occording to the CSV standard.

    SELECT * FROM ['SampleFiles/AirportCodes.csv' -Format=csv] WHERE [Column1] match 'Belgium' 

The input CSV files should be correctly formatted occording to RFC 4180: (explanation and examples based on Wikipedia)

CSV is a delimited data format that has fields/columns separated by the comma character and records/rows terminated by newlines.

    1997,Ford,E350
    2000,Mercury,Cougar
    
A record ends at a line terminator. However, line-terminators can be embedded as data within fields (see below).
All records should have the same number of fields, in the same order.
Any field may be quoted (that is, enclosed within double-quote characters). Some fields must be quoted (see below).

    "1997","Ford","E350"

Fields with embedded commas must be quoted.

    1997,Ford,E350,"Super, luxurious truck"

Fields with embedded double-quote characters must be quoted, and each of the embedded double-quote characters must be represented by a pair of double-quote characters.

    1997,Ford,E350,"Super, ""luxurious"" truck"

Fields can contain embedded line breaks, in which case they must be quoted.

    1997,Ford,E350,"Go get one now
    they are going fast"

Leading and trailing spaces and tabs are NOT trimmed automatically. This is conform RFC 4180, which states "Spaces are considered part of a field and should not be ignored."

    1997, Ford, E350

not same as

    1997,Ford,E350

#### Compatibility

Added in [*v2.4*](Release-notes#v240).

### -PROVIDER='data'

By adding `-PROVIDER='directory'`, the FROM clause doesn't read its data from a text file, but from a data source such as a database.

#### Extra options:

* -CLIENT
  The .net data provider to be used.  
  These standard providers are supported:
 
  * `System.Data.SqlClient`
  * `System.Data.Odbc`
  * `System.Data.OleDb`
  * `System.Data.OracleClient`

  Other custom data providers can be used: `MySql.Data.MySqlClient`, `System.Data.SQLite`, ...  Have a look at  http://www.sqlsummit.com/DataProv.htm for a list of possible data providers.

* -CONNECTIONSTRING

  The connectionstring defines how to connect using the data provider.  Every provider has its own connection string format.  For detailed information on how to use the connection string, depending on the data provider, you can check this website:  http://www.connectionstrings.com/  
  This feature makes it even possible to extract data from IBM AS/400, IBM Lotus Notes, Microsoft Access, Microsoft Active Directory, Microsoft Excel, Microsoft Exchange, Microsoft Project, PostgreSQL, VistaDB, Windows (Local index server), ...

#### Limitations

Currently, all columns are returned as datatype 'string'.  Null columns are returned as an empty string.

#### Example

    SELECT * 
      FROM 
      ['SELECT * FROM sys.tables'
        -provider='data' 
        -client='System.Data.SqlClient' 
        -connectionstring='Data Source=127.0.0.1\SqlExpress;Initial Catalog=master;Integrated Security=SSPI'
      ]

#### Compatibility 

Added in [*v2.3*](Release-notes#v230).

### -PROVIDER='directory'

By adding `-PROVIDER='directory'`, the FROM clause doesn't read its data from a text file, but from a directory listing of the file system.  
The returned columns are:

| Column | Description | Data type |
| --- | --- | --- |
| FullName | Filename including path and extension | String |
| Name | Filename excluding path and extension | String |
| Extension | File extension | String |
| Length | File size | Integer |
| CreationTime | File creation time | DateTime |
| LastWriteTime | File last modification time | DateTime |
| LastAccessTime | File last access time | DateTime |
| Attributes | File attributes | String |

The option `-RECURSE` can be used to list the files recursively.

#### Examples

    SELECT * FROM ['*.csv' -provider='directory']
    SELECT * FROM ['*.csv' -provider='directory' -recurse]
    SELECT * FROM ['*.csv' -provider='directory' -recurse] where filename like '%xxx%'
    
    -- Use the content of the files that were selected using the directory provider.
    SELECT * FROM [(select * from ['*.csv*' -provider='directory' -recurse] where filename like '%xxx%')]
    SELECT * FROM [(select * from ['*.csv' -provider='directory'] order by 1 desc)]
    -- Should be the same as: select * from ['*.txt' -descending]

#### Compatibility 

Added in [*v2.3*](Release-notes#v230).

## Compressed files

* Support for ZIP files without password.
* Support for additional compression files: 7-zip (.7z), TAR, GZip, BZIP2 and RAR.  Only compression files without password are currently supported.
SELECT * FROM [AirportCodes.7z]
  Added in [*v2.4*](Release-notes#v240).
