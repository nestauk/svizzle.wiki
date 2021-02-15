# Atlas resources

## Boundaries
  * administrative regions
    * admin levels:
      * https://en.wikipedia.org/wiki/List_of_administrative_divisions_by_country
      * https://en.wikipedia.org/wiki/Administrative_division#List
      * https://en.wikipedia.org/wiki/List_of_administrative_division_name_changes
    * sources:
      * GADM:
        * https://gadm.org/ (the problem with this is that it doesn’t seem to be open source https://gadm.org/about.html)
        * linked data pointing to GADM http://gadm.geovocab.org
        * license: [academic use and other non-commercial use](https://gadm.org/license.html)
      * GAUL (Global Administrative Unit Layer):
        * http://www.fao.org/geonetwork/srv/en/metadata.show
        * should be used by United Nations
      * NED:
        * website: https://www.naturalearthdata.com/
        * repo: https://github.com/nvkelso/natural-earth-vector
      * [WIKIDATA query for territorial units “introspection”](https://query.wikidata.org/#SELECT%0A%20%20%23%3Fcountry%20%3FcountryLabel%0A%20%20%3Fparent%20%3FparentLabel%0A%20%20%3FparentType%20%3FparentTypeLabel%0A%20%20%3Fchild%20%3FchildLabel%0A%20%20%3FchildType%20%3FchildTypeLabel%0AWHERE%0A%7B%0A%20%20%23%20a%0A%20%20%23%C2%A0%3Fstate%20wdt%3AP31%20wd%3AQ7275%20.%0A%20%20%0A%20%20%23%3Fcontinent%20wdt%3AP31%20wd%3AQ5107%20.%0A%20%20%23%3Fcountry%20wdt%3AP31%20wd%3AQ6256%20.%0A%20%20%23%3Fcity%20wdt%3AP31%20wd%3AQ515%20.%20%0A%20%20%0A%20%20%23%20country%20part%20of%20continent%0A%20%20%23%3Fcountry%20wdt%3AP30%20%3Fcontinent%20.%0A%20%20%0A%20%20%23%20city%20part%20of%20country%0A%20%20%23%3Fcity%20wdt%3AP17%20%3Fcountry%20.%0A%0A%20%20%23%3Fsub%20wdt%3AP361%20%3Fcountry%20.%0A%20%20%23wd%3AQ56061%20admin%20territorial%20entity%0A%20%20%0A%20%20%23%3Fcountry%20wd%3AQ56061%2a%20%3Fy%20.%0A%20%20%3Fparent%20wdt%3AP31%20%3FparentType%20.%0A%20%20%3FparentType%20wdt%3AP279%20wd%3AQ1048835%20.%0A%20%23%20%3Fparent%20wdt%3AP31%20wd%3AQ1048835%20.%0A%20%20%0A%20%20%3Fchild%20wdt%3AP31%20%3FchildType%20.%20%0A%20%20%3FchildType%20wdt%3AP279%20wd%3AQ1048835%20.%20%0A%0A%20%20%3Fparent%20wdt%3AP150%20%3Fchild%20.%0A%20%20%0A%20%20FILTER%20NOT%20EXISTS%20%7B%0A%20%20%20%20%3Fparent%20wdt%3AP576%20%3Fdate1%20.%0A%20%20%20%20%3Fchild%20wdt%3AP576%20%3Fdate2%20.%0A%20%20%7D%0A%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22%5BAUTO_LANGUAGE%5D%22.%0A%20%20%7D%0A%7D%0ALIMIT%20100)
  * statistical regions
    * Europe
      * LAU (Local Administrative Units): https://ec.europa.eu/eurostat/web/nuts/local-administrative-units
      * TERCET (territorial typologies): https://ec.europa.eu/eurostat/web/nuts/tercet-territorial-typologies
      * NUTS
        * download page:
          * https://ec.europa.eu/eurostat/web/gisco/geodata/reference-data/administrative-units-statistical-units/nuts
          * api/permalinks: https://ec.europa.eu/eurostat/cache/GISCO/distribution/v2/nuts/
        * [WIKIDATA query](https://query.wikidata.org/#SELECT%20%3Fregion%20%3FregionLabel%20%3Fnuts%20%3FnutsLabel%0AWHERE%0A%7B%0A%20%20%3Fregion%20wdt%3AP605%20%3Fnuts.%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%20bd%3AserviceParam%20wikibase%3Alanguage%20%22en%22.%20%7D%0A%7D)
        * SEMICeu (geojson): https://github.com/SEMICeu/NUTS_pilot/tree/master/datasets
        * [NUTS documentation (EUROSTAT)](https://data.europa.eu/euodp/en/data/dataset/ESTAT-NUTS-classification)
        * [NUTS history](https://ec.europa.eu/eurostat/web/nuts/history)

           <img width="759" alt="Screenshot 2020-03-06 at 14 17 56" src="https://user-images.githubusercontent.com/1309648/76091391-6071a000-5fb5-11ea-8381-c68eb0f7fa9d.png">
    * UK
      * [Hierarchy of UK statistical regions](https://geoportal.statistics.gov.uk/search?collection=Document&sort=name&tags=DOC_HRSG%2CDEC_2019)
       <img width="1447" alt="Screenshot 2020-03-06 at 14 37 13" src="https://user-images.githubusercontent.com/1309648/76092864-0920ff00-5fb8-11ea-9b44-85d98d2aae1c.png">
  * postcodes:
    * Geonames: http://www.geonames.org/postal-codes/

## Coordinate systems

* https://epsg.io/
* https://spatialreference.org/ref/epsg/?page=1
* ISO Geodetic Registry: https://geodetic.isotc211.org/

## Schema, ontologies and Linked Open Data
  * ISO TC 211 (Geographic technology standard models & schemas):
    * wesite: https://www.isotc211.org/
    * Github repo for ontologies: https://github.com/ISO-TC211/ontologies
    * Geolexica website (Multi-Lingual Glossary of Terms): https://www.geolexica.org/
    * Terminology: https://github.com/ISO-TC211/TMG
    * (+ they have XML Schemas and UML Models links on the website)
    * [page with all standards by ISO/TC 211 (Geographic information/Geomatics)](https://www.iso.org/committee/54904/x/catalogue/)
  * Geonames:
    * docs: http://www.geonames.org/ontology/documentation.html
    * dump: http://download.geonames.org/export/dump/
    * list of features: http://www.geonames.org/statistics/total.html (the section "Administrative", `A.*` seems relevant)
  * list of geographical ontologies: https://lov.linkeddata.es/dataset/lov/vocabs?&tag=Geography
  * Ontologies in the Geographic Information Sector: https://www.researchgate.net/publication/226648438_Ontologies_in_the_Geographic_Information_Sector
  * GADM schema: https://gadm.org/metadata.html
  * GML: https://www.opengeospatial.org/standards/gml
  * Very good review of the landscape, that we can use as a base to lay down (or adopt) a geo ontology I think:
http://www.smartopendata.eu/sites/default/files/SmartOpenData%20D3.%201%20Review%20of%20geographic%20resources%20metadata%20and%20related%20metadata%20standards.pdf
  * NUTS vocabulary: https://lod-cloud.net/dataset/nuts-geovocab
  * NUTS LOD (EUROSTAT): https://ec.europa.eu/eurostat/web/nuts/linked-open-data
  * wikidata:
    * wikidata ontology: https://www.wikidata.org/wiki/Wikidata:WikiProject_Ontology
    * wikidata classes: https://www.wikidata.org/wiki/Wikidata:WikiProject_Ontology/Classes
    * mapping with external ontologies: https://www.wikidata.org/wiki/Wikidata:WikiProject_Ontology/Mapping
    * modelling: https://www.wikidata.org/wiki/Wikidata:WikiProject_Ontology/Modelling
  * https://lod-cloud.net/clouds/geography-lod.svg: Geonames and DBPedia seem the 2 more connected endpoints
    <img width="1095" alt="Screenshot 2020-01-13 at 17 32 15" src="https://user-images.githubusercontent.com/1309648/75975814-1e6f2e00-5ed1-11ea-927a-907149a101e0.png">
  * OpenStreetMap
    * schema: https://wiki.openstreetmap.org/wiki/Osm2pgsql/schema
    * tags: https://taginfo.openstreetmap.org/

## Geoportals and infrastructure
  * ONS: http://geoportal.statistics.gov.uk/
  * List of GIS data sources: https://en.wikipedia.org/wiki/List_of_GIS_data_sources#Global
  * List of geoportals: https://en.wikipedia.org/wiki/Geoportal#List_of_geoportals
  * EUROSTAT data portal: https://data.europa.eu/
  * INSPIRE:
    * About: https://inspire.ec.europa.eu/about-inspire/563
    * Data specifications: https://inspire.ec.europa.eu/data-specifications/2892
    * Geoportal: https://inspire-geoportal.ec.europa.eu/
    * Training: https://inspire.ec.europa.eu/portfolio/training-library
    * Geospatial Knowledge Base (GKB) Training Platform https://www.geo-train.eu/
  * ArcGIS Servers:
    * Types of services: https://enterprise.arcgis.com/en/server/latest/publish-services/windows/what-types-of-services-can-you-publish.htm
    * Geodatabase design: https://desktop.arcgis.com/en/arcmap/latest/manage-data/geodatabases/an-overview-of-geodatabase-design.htm
    * ICACI: [Guidelines of Best Practice for the Acquisition, Storage, Maintenance and Dissemination of Fundamental Geo‐Spatial Datasets (PDF)](http://sdistandards.icaci.org/wp-content/uploads/2014/10/MAfA_SectionC_Integrated_V10.pdf)

## Standardization bodies
  * ISO TC 211: [comittee website](https://committee.iso.org/home/tc211)
  * OGC (Open Geospatial Consortium): https://www.ogc.org/
  * ICACI (International Cartographic Association):
    * website: https://icaci.org/
    * standards: https://wiki.icaci.org/index.php?title=Standards
