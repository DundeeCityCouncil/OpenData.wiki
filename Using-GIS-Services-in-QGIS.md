Adding and using a Web Map Service  

A Web Map Service (WMS) lets you add our layers to your map, where you can use the identify tool to find out more information about a feature - for example the capacity of a proposed housing site.

From the subsequent window select NewSelect the Add WMS/WMTS Icon from the left hand toolbar  
![QGIS WMS Button](https://raw.githubusercontent.com/DundeeCityCouncil/OpenData/master/wiki_resources/qgis-wms-1.png)
From the subsequent window select New  
![QGIS WMS Dialogue](https://raw.githubusercontent.com/DundeeCityCouncil/OpenData/master/wiki_resources/qgis-wms-2.png)
Create a memorable name for the connection and fill in the URL for the Web Map Service which you get from the metadata. It will have WMS in the address and for local plans this is: 
http://inspire.dundeecity.gov.uk/geoserver/ldp/wms?service=WMS&version=1.3.0&request=getCapabilities
  
Click Okay and then Connect  
![QGIS 3](https://raw.githubusercontent.com/DundeeCityCouncil/OpenData/master/wiki_resources/qgis-wms-3.png)
 You can then load individual layers from the data set. This connection is now stored permanently and can be recalled at any time by clicking the Add WMS/WMTS Icon again and selecting it from the drop down menu then clicking Connect.  

 





#### Further Information
You can follow the [QGIS Web Map Services tutorial](https://docs.qgis.org/2.6/en/docs/training_manual/online_resources/wms.html) for more examples of how to use web services in QGIS. 