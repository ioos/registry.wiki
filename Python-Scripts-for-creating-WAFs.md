Eric Bridger (NERACOOS) created a small python 2.7 script for running ncISO from the command line and creating a WAF with the ISO records produced by an NGDC ncISO THREDDS crawler (http://www.ngdc.noaa.gov/eds/tds/)  which is available at:
https://github.com/neracoos-open/neracoos_catalog

Script for creating a WAF with ISO records produced by an NGDC THREDDS crawler http://www.ngdc.noaa.gov/eds/tds/

The resulting NERACOOS Univ. of Maine WAF is viewable here:
http://www.neracoos.org/WAF/UMaine/iso/
representing the THREDDS Catalog at:
http://www.neracoos.org/thredds/UMO_historical_realtime_agg.html

A nice feature of this approach is that both the SOS and OPeNDAP services endpoints served via TDS are found by the ncISO crawler.

Example of Bash script approach 

#!/bin/bash
for full_cat in http://tds.marine.rutgers.edu/thredds/catalog/roms/espresso/2013_da/avg_Best
/catalog.xml \
http://tds.marine.rutgers.edu/thredds/catalog/roms/espresso/2013_da/his_Best/catalog.xml \
http://tds.marine.rutgers.edu/thredds/roms/espresso/2009_da/catalog.xml
do
  echo $full_cat
  java -Xms1024m -Xmx1024m -jar /usgs/data2/rsignell/waf/ncISO-2.3.jar \
    -ts ${full_cat} -num 100000 -depth 20 -iso true \
    -waf /usgs/data2/rsignell/waf/data/rutgers
done

===========

See https://github.com/kwilcox/thredds_crawler#use-case for a script that can be used to harvest ISO files from THREDDS catalogs. Both CeNCOOS and AOOS use something very similar to harvest ISO files into WAFs. There is also a higher level package that uses thredds_crawler internally to harvest THREDDS catalogs: https://github.com/asascience-open/metadown. metadown also supports harvesting from GeoNetwork.

===========



#!/bin/bash
for full_cat in http://tds.marine.rutgers.edu/thredds/catalog/roms/espresso/2013_da/avg_Best
/catalog.xml \
http://tds.marine.rutgers.edu/thredds/catalog/roms/espresso/2013_da/his_Best/catalog.xml \
http://tds.marine.rutgers.edu/thredds/roms/espresso/2009_da/catalog.xml
do
  echo $full_cat
  java -Xms1024m -Xmx1024m -jar /usgs/data2/rsignell/waf/ncISO-2.3.jar \
    -ts ${full_cat} -num 100000 -depth 20 -iso true \
    -waf /usgs/data2/rsignell/waf/data/rutgers
done