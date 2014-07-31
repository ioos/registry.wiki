Solution for #37 : [Fix uomIdentifier error in NcML to ISO transform](https://github.com/ioos/registry/issues/37)

The ISO transform that is a part of the EMMA harvesting process was not modifying the units when they are encoded in the NcML <attribute name="units" value="seconds since 1970-01-01 00:00:00 UTC"/>.  This causes errors in the resulting ISO output.  The transform should truncate this value so that the ISO only outputs ‘seconds’.  
The uomidentifier problem was fixed in the transform.  The solution was an update to the transform file that handles many, but not all of the ISO 8601 duration times.  The inability of the transform to handle durations was the cause of many validation errors in the resulting ISO metadata.  The fix addresses the following types of ISO validation errors:
* ' '' is not a valid value of union type 'UomIdentifier'.' 
* 'seconds since 1970-01-01 0:0:0' is not a valid value of union type 'UomIdentifier'.
* 'P1D' is not a valid value for 'double'.

This is the copy of the updated ncISO XSL: 
http://www.ngdc.noaa.gov/metadata/published/views/nciso2.0/UnidataDD2MI.xsl



Solution for issue #4: 52N entries in registry are strange
