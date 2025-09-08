# PDOK OGC API Lecture

## Assignments

Use your laptop.

### Development Path OGC API's
#### Assignment 1

- Create queries with a relevant use case that return more than 10,000 records for an OGC API Features service. Available OGC APIs can be found at https://api.pdok.nl/.
- Execute this query using a GIS client of your choice: find a section in one of our OGC APIs that exceeds the limit of 10,000 features.

**Connecting to an OGC API Features in QGIS**

1. **Find the API endpoint:** Locate the root URL of the OGC API Features service you want to use.
2. **Open QGIS:** Launch QGIS and go to `Layer > Add Layer > Add WFS - OGC API Feature Layer`.
3. **Add the URL:** Click on "New".
4. **Name the connection:** Paste the URL of the OGC API Features service into the "URL" field. Click OK.
5. **Connect:** Select the new connection and click "Connect"; QGIS will attempt to retrieve the data.
6. **Select the feature collection:** If the connection is successful, you can select the desired feature collection in the dialog.
7. **Add to map:** Click "Add" to add the feature collection to your map.
8. **Zoom to the appropriate level to view features.**
9. _For PDOK OGC APIs and background maps:_ **Install and use the PDOK plugin** ( https://plugins.qgis.org/plugins/pdokservicesplugin/ )

#### Assignment 2:
Download more than 1000 records using a client of your choice:

- **QGIS:** Check which calls QGIS makes (`F12` in QGIS gives access to the logs).
- **Advanced:** Use `ogr2ogr` to download more than 1,000 records.

### Time and OGC API's
#### Assignment 1
- Load a temporal WMS from KNMI for the [Minimum temperature of 1 day](https://anonymous.api.dataplatform.knmi.nl/wms/adaguc-server?DATASET=Tn1) into QGIS and step through it in time.
- Compare this with the [Precipitation radar forecast](https://anonymous.api.dataplatform.knmi.nl/wms/adaguc-server?DATASET=radar_forecast)

Configure a temporal WMS (example with QGIS 3.40.5)

WMS URL:
`https://anonymous.api.dataplatform.knmi.nl/wms/adaguc-server?DATASET=Tn1`

![Minimum Temperature Configuration](images/Minimumtemperatuur_configuratie.png)

Select the correct layer

![Minimum Temperature Capabilities](images/Minimumtemperatuur_capabilities.png)

When loading, a clock icon is visible:

![Minimum Temperature Layer](images/Minimumtemperatuur_laag.png)

If not, choose the correct setting under Layer Temporal Settings:

![Layer Temporal Settings](images/Tijdbeheer_laag.png)

You can now enable temporal control using the clock icon in the top ribbon:

![QGIS Clock Icon](images/klokje_qgis.png)

This allows you to step through the temporal data:

![Temporal Control Menu](images/tijdbeheer_menu.png)

#### Assignment 2
- Go to the road segments collection of the OGC API Features [from the BGT](https://api.pdok.nl/lv/bgt/ogc/v1/collections/wegdeel) and search for a location without applying a temporal filter.
- Do the same and now search for road segments at a specific moment in time.
- Load the same data into QGIS and find a way to step through this data temporally, similar to the KNMI data.

### Standardisation
#### Assignment 1a

- The naming convention for government APIs is described [here](https://gitdocumentatie.logius.nl/publicatie/api/adr/2.0.2/#resources).
- The naming convention for tables in Postgres is described [here (see TIP)](https://www.postgresql.org/docs/17/ddl-basics.html#DDL-BASICS).
- REST APIs (basis for the OGC API standard) are described [here](https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm#sec_5_2_1_1).
- How do the above specifications and styles handle singular and plural naming?

#### Assignment 1b
- Does the [Street Furniture BGT collection](https://api.pdok.nl/lv/bgt/ogc/v1/collections/straatmeubilair) comply with the naming conventions?
- Provide advice to PDOK on how to handle this.

#### Assignment 2
- Request geodata with a different CRS in QGIS than CRS84.
- How does QGIS handle this?
