
## $FILENAME

Returns current filename (without path).  

### EXAMPLE

    SELECT DISTINCT $filename FROM ['SampleFiles\*' -recurse]
    -- Returns:
         AirportCodes.csv
         AirportCodes.csv.zip
         AirportCodesTwice.zip
         CountryList.csv
         IP2Country.csv.zip
         Tennis-ATP-2011.csv
         AirportCodes2.csv
         AirportCodes2.csv.zip

### Compatibility

Updated in [*v2.2*](Release-notes#v220).

## $FULLFILENAME

System variable $fullfilename: Current full filename (with complete absolute path).
This variable is only valid in the context of a running query.

### Example

    SELECT DISTINCT $fullfilename FROM ['SampleFiles\*' -recurse]
    -- Returns:
         C:\Data\SampleFiles\AirportCodes.csv
         C:\Data\SampleFiles\AirportCodes.csv.zip
         C:\Data\SampleFiles\AirportCodesTwice.zip
         C:\Data\SampleFiles\CountryList.csv
         C:\Data\SampleFiles\IP2Country.csv.zip
         C:\Data\SampleFiles\Tennis-ATP-2011.csv
         C:\Data\SampleFiles\SubFolder\AirportCodes2.csv
         C:\Data\SampleFiles\SubFolder\AirportCodes2.csv.zip

### Compatibility

Added in [*v2.2*](Release-notes#v220).
