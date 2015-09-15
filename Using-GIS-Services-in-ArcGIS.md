ArcGIS Desktop supports both Web Map Services and Web Feature Services published by Dundee City Council. 

To find information to add to your map you can browse our [geoportal](http://inspire.dundeecity.gov.uk/geoportal) to find a layer's WMS or WFS URL.  For this example we'll be using the [Local Development Plan Datasets](http://inspire.dundeecity.gov.uk/geoportal/catalog/search/resource/details.page?uuid=%7B062A4D65-71F5-41A7-BD11-0E10544EA021%7D).  The examples here are from ArcGIS 10.3 however the process is similar in earlier versions.

We're sorry but as you can see in the metadata the Local Plan Dataset is not open data - it's published under the [Ordnance Survey INSPIRE End User Licence](http://www.dundeecity.gov.uk/chiefexec/GIS/INSPIRE/licence) instead.

## Adding and using a Web Map Service
A Web Map Service (WMS) lets you add our layers to your map, where you can use the identify tool to find out more information about a feature - for example the capacity of a proposed housing site.

1. From the Add Data.. button select **GIS Servers** and then **Add WMS Server**
2. For the URL enter the Web Map Service URL from the metadata, it will contain WMS in the address and for local plans this is http://inspire.dundeecity.gov.uk/geoserver/ldp/wms?service=WMS&version=1.3.0&request=getCapabilities
3. Select **Get Layers** to test the service, which will now show you the layers available:
![ArcGIS WMS Get Layers Dialogue](https://github.com/DundeeCityCouncil/OpenData/blob/master/wiki_resources/arcgis-wms-dialogue.png)
4. Press OK to save the WMS in your GIS Servers Connections.  _It's a good idea to rename the connection that is created to something more helpful_.
5. Add the layers to your map by selecting the new connection.


#### Further Information
The ArcGIS [OGC Service Layers Online help](http://desktop.arcgis.com/en/desktop/latest/map/web-maps-and-services/about-using-ogc-service-layers.htm) provides further information on [using Web Map Services](http://desktop.arcgis.com/en/desktop/latest/map/web-maps-and-services/adding-wms-services.htm) and [Web Feature Services](http://desktop.arcgis.com/en/desktop/latest/map/web-maps-and-services/adding-a-wfs-service-to-arcmap.htm) in ArcGIS Desktop.
