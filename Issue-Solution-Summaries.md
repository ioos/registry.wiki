Solution for #37 : [Fix uomIdentifier error in NcML to ISO transform](https://github.com/ioos/registry/issues/37)

The ISO transform that is a part of the EMMA harvesting process was not modifying the units when they are encoded in the NcML <attribute name="units" value="seconds since 1970-01-01 00:00:00 UTC"/>.  This causes errors in the resulting ISO output.  The transform should truncate this value so that the ISO only outputs ‘seconds’.  
The uomidentifier problem was fixed in the transform.  The solution was an update to the transform file that handles many, but not all of the ISO 8601 duration times.  The inability of the transform to handle durations was the cause of many validation errors in the resulting ISO metadata.  The fix addresses the following types of ISO validation errors:
* ' '' is not a valid value of union type 'UomIdentifier'.' 
* 'seconds since 1970-01-01 0:0:0' is not a valid value of union type 'UomIdentifier'.
* 'P1D' is not a valid value for 'double'.

This is the copy of the updated ncISO XSL: 
http://www.ngdc.noaa.gov/metadata/published/views/nciso2.0/UnidataDD2MI.xsl



**Solution for issue #4: [52N entries in registry are strange] (https://github.com/ioos/registry/issues/4)**

The issue: When using CSW to query the GeoPortal, whenever an IOOS 52N instance comes back, I get these url patterns in the references:

[{'scheme': 'urn:x-esri:specification:ServiceType:distribution:url',
  'url': 'http://sos.aoos.org/sos/sos/json http://sos.aoos.org/sos/sos/pox http://sos.aoos.org/sos/sos/soap?service=SOS&request=GetCapabilities'},
{'scheme': 'urn:x-esri:specification:ServiceType:distribution:url',
  'url': 'http://sos.aoos.org/sos/sos/kvp??service=SOS&request=GetCapabilities'},
{'scheme': 'urn:x-esri:specification:ServiceType:sos:url',
  'url': 'http://sos.aoos.org/sos/sos/json http://sos.aoos.org/sos/sos/pox http://sos.aoos.org/sos/sos/soap?service=SOS&request=GetCapabilities'},
{'scheme': 'urn:x-esri:specification:ServiceType:sos:url',
  'url': 'http://sos.aoos.org/sos/sos/kvp??service=SOS&request=GetCapabilities'}]

Can anyone shed some light on why this happens? A URL with three space-separated URLs in it (is this expected?) and then the URL with the double ‘?’ character - which if visited will give you "The value for the parameter 'service' is missing in the request!” (because it thinks the second ‘?’ is part of the query-arg).

Solutions for fixing (Option #1):  
@daf @amilan17 Looks like this still needs to be resolved (see #20). Browsing the catalog, it looks like for WMS endpoints only a full GetCapabilities URL is being provided, so should the same happen for SOS resources? In other words, the SOS harvesting process would produce a single KVP GetCapabilitesurn:x-esri:specification:ServiceType:sos:url?

[{'scheme': 'urn:x-esri:specification:ServiceType:sos:url',
'url': 'http://sos.aoos.org/sos/sos/kvp?service=SOS&request=GetCapabilities&acceptVersions=1.0.0'}]

Research found on SOS URLs:
1. The SOS to ISO transform currently does NOT augment or change the original URLs provided.
2. The Geoportal query for determining whether a URL is SOS is looking for this string: "service=SOS". If it does not find this string in the URL then the CSW query results identify it as merely a distribution url.
There are a couple options for addressing this mismatch. 
1. The original SOS service encodes full URLs, including the string 'service=SOS' and logic in the transform and CSW remain unchanged. This is easiest for me, but maybe more work for you. Does anyone know if the SOS schema allows for that? Or if that is contrary to recommended practices?. 
2. The transform from SOS to ISO can append SOS URLs with the appropriate values (e.g.'service=SOS&request=GetCapabilities'). This is challenging, because there is a relatively large variety of URL encodings and it is difficult to account for all and may result in other different types of URL errors. I don't think we should do this. 
3. The Geoportal query can be altered to look for only 'sos' or 'SOS' in the URL to identify it properly for CSW queries. This might result in some URLs accidentally getting tagged as a sensor observation service (e.g. http://sos.noaa.gov/). I think this is the most simple solution, but it may take a little longer to redeploy Geoportal with the new updates.
If we can get a consensus on the best approach - I can move forward with addressing this however decided.

For reference: Summary of the variety of SOS URL encodings across the IOOS metadata 
http://sos.aoos.org/sos/sos/json
http://sos.cencoos.org/sos/sos/kvp?
http://sos.aoos.org/sos/sos/pox
http://sos.aoos.org/sos/sos/soap
http://www.weatherflow.com/sos.pl
http://www.weatherflow.com/sos.pl?service=SOS&request=GetCapabilities
http://sos.maracoos.org/stable/sos/wflow44554-agg.ncml
http://habu.apl.washington.edu/pyws/sos.py?service=SOS&request=GetCapabilities
http://habu.apl.washington.edu/pyws/sos.py
http://sdf.ndbc.noaa.gov/sos/server.php
http://www.neracoos.org/thredds/sos/UMO/DSG/SOS/A01/Aanderaa/HistoricRealtime/Agg.ncml?service=SOS&version=1.0.0&request=GetCapabilities
http://opendap.co-ops.nos.noaa.gov/ioos-dif-sos/SOS?service=SOS&request=GetCapabilities
http://opendap.co-ops.nos.noaa.gov/ioos-dif-sos/SOS
http://oos.soest.hawaii.edu/thredds/sos/hioos/wqb/wqbknagg?service=SOS&version=1.0.0&request=GetCapabilities

The short version of the proposed solution:
1.	Serve ready-to-use GetCapabilities URLs (not just the service GET root URL), e.g. URLs like
http://ioossos.axiomalaska.com/52n-sos-ioos-stable/sos/kvp?service=SOS&request=GetCapabilities&AcceptVersions=1.0.0
and not just
http://ioossos.axiomalaska.com/52n-sos-ioos-dev/sos/kvp?
2.	Use the following xpath query to extract the service GET root URL from a Capabilities response (and discard the other URLs):
/sos:Capabilities/ows:OperationsMetadata/ows:Operation[@name='GetCapabilities']/ows:DCP/ows:HTTP/ows:Get/@xlink:href
This can be shortened a little if needed:
//ows:Operation[@name='GetCapabilities']/ows:DCP/ows:HTTP/ows:Get/@xlink:href
@emiliom AFAIK there's nothing to be fixed with i52n here, so there's no minimum version needed (although I'm sure if you went back far enough... ;) ).

Stylesheet was updated to append
service=SOS&request=GetCapabilities&acceptVersions=1.0.0
OR
?service=SOS&request=GetCapabilities&acceptVersions=1.0.0
to the getCapabilities URL.
The logic might be too simple for ALL SOS URLs, but it does address many of the existing URLs.
This is the updated XSL: 
http://www.ngdc.noaa.gov/metadata/published/views/SensorObservationService/SOS2ISO_MI.xsl

And 

Concatenation bug was resolved although we still continue to get repeated URLs in the CSW responses, because the ISO translation picks up both the Get and Post URLs associated with each operation type.
<ows:Operation name="GetCapabilities">
<ows:DCP>
<ows:HTTP>
<ows:Get xlink:href="http://sdf.ndbc.noaa.gov/sos/server.php"/>
<ows:Post xlink:href="http://sdf.ndbc.noaa.gov/sos/server.php"/>
</ows:HTTP>
