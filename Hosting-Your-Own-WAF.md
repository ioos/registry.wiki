**This describes how to host and manage your own Web Accessible Folder for ISO metadata.  Issues encountered in the community will be summarized to facilitate WAFs.  The setting-up of a WAF is strongly encouraged to ease the harvesting process by the IOOS Registry (NGDC EMMA).**

**Guidance for hosting a WAF**
**1. Creating and hosting your own Web Accessible Folder of ISO metadata**
  *  Using ncISO to create metadata for THREDDS catalogs
    *  Tips for creating [well curated](https://github.com/ioos/registry/issues/35#issuecomment-47395946) THREDDS Catalogs
    * [ncISO Home](http://www.ngdc.noaa.gov/eds/tds/)
  *  Pulling ISO records from ERDDAP
  *  Getting ncISO (or thredds_crawler) to parse multiple service types from catalog entries (issue #36)
  *  OWS to ISO: Creating an ISO document from an OGC Web Services GetCapabilities document (or URL)
  *  [Simple python script to run ncISO and create a WAF](https://github.com/neracoos-open/neracoos_catalog/tree/master/src/MetadataWAF)

**Issues with establishing a WAF**

**1. Summary of how issue was confronted and resolved with using a standalone ncISO**

A standalone version on ncISO was used here rather than a version embedded with a THREDDS server for the purpose of generating valid ISO metadata that can be imported into a PyCSW server.  Before we move ahead, this issue was preceded by a discussion started with Dan Ramage’s (USC) search for a python tool that can generate a PyCSW supported format from a THREDDS server output,  Dan, at the time, was implementing a PyCSW server.  It was underscored that the ncISO THREDDS plugin will crawl the THREDDS server to produce ISO 19115-2 metadata files.  These files can be ingested by the NGDC EMMA, Geoportal and PyCSW server implementation.  The files can support creation of a WAF, which the IOOS Program strongly encourages RAs take up to facilitate the harvesting of IOOS metadata by NGDC’s EMMA.  

The next few paragraphs describe the problems encountered to get the standalone ncISO, run on the command line, to use the modified xsl files https://github.com/pacioos/threddsIso created by John Maurer (PacIOOS) to look for the THREDDS specific tags for services and correctly add the service names.    

Dan’s command line looked like this: 
```
java -Xms1024m -Xmx1024m -jar ncISO-2.3.jar \
 -xslt /home/madrona/pycsw/metadata/UnidataDD2MI.xsl \
-ts http://tds.secoora.org/thredds/catalog_platforms.xml \
-num 1 -depth 20 -iso true -waf /home/madrona/pycsw/metadata/waf/usc
```
He did not get the correct links in the ISO metadata.  The files in the ncML directory seem to have the appropriate entries, but the correct links in the ISO metadata were not sent back:     
```
    <group name="services">
      <attribute name="opendap_service" value="http://tds.secoora.org/thredds/dodsC/usf.c21.weatherpak.nc" />
      <attribute name="sos_service" value="http://tds.secoora.org/thredds/sos/usf.c21.weatherpak.nc?service=SOS&amp;version=1.0.0&amp;request=GetCapabilities" />
    </group>
```
In the iso, there are gmd:protocol entries for "http" but nothing else.

Dan’s command line looked like this: 
```
java -Xms1024m -Xmx1024m -jar ncISO-2.3.jar -xslt /home/madrona/pycsw/metadata/UnidataDD2MI.xsl -ts http://tds.secoora.org/thredds/catalog_platforms.xml -num 1 -depth 20 -iso true -waf /home/madrona/pycsw/metadata/waf/usc
```
He did not get the correct links in the ISO metadata.  The files in the ncML directory seem to have the appropriate entries, but the correct links in the ISO metadata were not sent back:     
```
    <group name="services">
      <attribute name="opendap_service" value="http://tds.secoora.org/thredds/dodsC/usf.c21.weatherpak.nc" />
      <attribute name="sos_service" value="http://tds.secoora.org/thredds/sos/usf.c21.weatherpak.nc?service=SOS&amp;version=1.0.0&amp;request=GetCapabilities" />
    </group>
```
In the iso, there are `gmd:protocol` entries for "http" but nothing else.

With some help from Dave Neufeld, the resultant metadata files were able to be imported into a PyCSW server and produce services.  Dan was able to see OPeNDAP and OGC: WMS from this command line:   
```
java -Xms1024m -Xmx1024m -jar ncISO-2.3.jar -custom true \
–xsl UnidataDD2MI.xsl –ts http://tds.secoora.org/thredds/catalog_platforms.xml \
-num 1 -depth 20 -iso true -waf /home/madrona/pycsw/metadata/waf/usc
```
The xsl modifications made by John Maurer can be found in github and accomplishes these three things:  
1) Adds gmd:protocol elements to all service end points (srv:SV_ServiceIdentification) identifying them as either OPeNDAP:OPeNDAP, UNIDATA:NCSS, OGC:WMS, OGC:WCS, or OGC:SOS--the appropriate valids from this list: https://github.com/OSGeo/Cat-Interop/blob/master/LinkPropertyLookupTable2.csv.
2) Add GCMD Location Keywords from THREDDS catalog metadata: all "geospatialCoverage > name" entries.
3) Adds each "viewer" entry from the THREDDS catalog metadata as an additional gmd:distributorTransferOptions.

To recap, the problem described here pertains to the use of ncISO to spawn ISO metadata files for a PyCSW service.  



