#### Danilo III O. Gonzales
#### MS Green Data Science (SN 29225)
## **Exercise 7: Data Sources**

**Table 1** <br>
*Possible Data Sources for Aquaculture Monitoring in the Philippines*
|Title|Topic/Domain|Data Provider|URL|License|Data Download Format|Existence of API|Open Data Classification|
|---|:---:|---|---|:---:|:---:|---|:---:|
|Global Aquaculture Production|Aquaculture|Food and Agriculture Organization of the United Nations (FAO)|[FAO - Fishery Statistical Collections fact sheets Global Aquaculture Production](https://www.fao.org/fishery/en/collection/aquaculture?lang=en)|CC BY 4.0|`CSV`|None|⭐⭐⭐|
|Philippines Aquaculture Production| Aquaculture| Philippine Statistics Authority (PSA)| [Aquaculture: Volume of Production by Geolocation, Aquafarm Type, Species, Year and Quarter via OpenStat of PSA](https://openstat.psa.gov.ph/PXWeb/pxweb/en/DB/DB__2E__FS/0072E4GVAP0.px/?rxid=bdf9d8da-96f1-4100-ae09-18cb3eaeb313)| CC BY|`TXT`,`CSV`, `XLSX` | None|⭐⭐⭐
|Philippines - Subnational Administrative Boundaries| Administrative Boundaries | National Mapping and Resource Information Authority (NAMRIA); Philippines Statistics Authority (PSA); OCHA Philippines | https://data.humdata.org/dataset/cod-ab-phl | CC BY-IGO|`XLSX`, `SHP`, `EMF`|None|⭐⭐⭐|
| Sentinel-2 Images for Surface Reflectance| Earth Observation, Satellite Imagery | European Space Agency (ESA), Copernicus Programme        | https://dataspace.copernicus.eu/ <br> https://stacspec.org/en/tutorials/access-sentinel-2-data-aws/ <br> https://documentation.dataspace.copernicus.eu/APIs/OData.html| CC BY 4.0 | `GeoTIFF`, `JPEG`, `PNG` | Yes (via SpatioTemporal Asset Catalog (STAC) API, OData API and Google Earth Engine) |⭐⭐⭐⭐|
| Top-of-Atmosphere Reflectance images from Diwata-2 SMI L1C | Remote Sensing, Water Quality, Coastal Monitoring | University of the Philippines; Philippine Space Agency (PhilSA) | https://catalog.data.philsa.gov.ph/collections/diwata-2 | CC BY-SA 4.0   | `GeoTIFF`, `JPEG`, `PNG` | Yes (via STAC API) |⭐⭐⭐⭐|
| ESA WorldCover | Land Cover, Environmental Monitoring | ESA / Copernicus Programme | https://esa-worldcover.org/en | CC BY 4.0 | `GeoTIFF` | Yes (Via Google Earth Engine and Terrascope) | ⭐⭐⭐⭐ |
| CHIRPS v3 Rainfall Dataset     | Rainfall, Climate Monitoring | Climate Hazards Center, University of California Santa Barbara  | https://www.chc.ucsb.edu/data/chirps3                            | CC BY 4.0   | `GeoTIFF`, `NetCDF`, `CSV`       | Yes (via Google Earth Engine and rOpenSci) |⭐⭐⭐⭐|
| CHIRTS Daily Temperature    | Air Temperature, Climate Monitoring | Climate Hazards Center (UCSB), USAID, FEWS NET | https://www.chc.ucsb.edu/data/chirtsdaily                    | CC BY 4.0 | `GeoTIFF`, `NetCDF`, `CSV`      | Yes (via Google Earth Engine and rOpenSci) |⭐⭐⭐⭐|    
|FishBase – Global Fish Species Database| Fish Species, Biology| FishBase |https://www.fishbase.org/search.php| CC BY-NC| `XML`,`JSON`,`JPEG`, `TXT/PDF`, `EML/RTF`| Yes (via rOpenSci)|⭐⭐⭐|

*Note.* CSV = comma-separated values; TXT = plain text file; XLSX = Microsoft Excel spreadsheet; SHP = ESRI shapefile; EMF = enhanced metafile; GeoTIFF = georeferenced tagged image file format; JPEG = joint photographic experts group image format; PNG = portable network graphics; NetCDF = network common data form; JSON = JavaScript object notation; PDF = portable document format; EML = email message format; RTF = rich text format; XML = extensible markup language. These abbreviations apply to all datasets included in the table.

## **Exercise 8: Find and Use of Data Online**
### 1. Identify if an API is available
**Table 2**<br>
*Overview of Data Platforms and Availability of Application Programming Interfaces (APIs)*
| Platform                       | URL                                                             | Path to API information | Documentation URL | Example API URL | Data format |
|--------------------------------|-----------------------------------------------------------------|--------------------------|------------------|---------|-------------|
|GBIF| https://www.gbif.org/| `Home → Get data → GBIF API`|[GBIF Technical Documentation](https://techdocs.gbif.org/en/)|[GBIF API URL](https://api.gbif.org/v1/) | `JSON`
|Eurostat| https://ec.europa.eu/eurostat/ |`Home → Data → Web Services/API` | [Eurostat User Guide: Data Access to API](https://ec.europa.eu/eurostat/web/user-guides/data-browser/api-data-access) |[CATALOGUE](https://ec.europa.eu/eurostat/api/dissemination/catalogue/catalogue.wadl) <br><br> [Eurostat Statistics API](https://ec.europa.eu/eurostat/api/dissemination/statistics/1.0/statistics-rest.wadl) <br><br> [Eurostat SDMX 3.0 API](https://ec.europa.eu/eurostat/api/discover/sdmx-3/rest.wadl) <br><br> [Eurostat SDMX 2.1 API](https://ec.europa.eu/eurostat/api/discover/sdmx-2/rest.wadl)  <br>  | Statistics API: <br> `JSOS-stat 2.0` <br><br>  SDMX 3.0 API: <br> `SDMX-ML 3.0` `SDMX-CSV 2.0` `JSON-stat 2.0` `TSV`  `SDMX-ML 2.1` <br><br>  SDMX 2.1 API: <br> `SDMX-ML 2.1` `SDMX-CSV 1.0` `JSON-stat 2.0` `TSV`   <br>
|INE| https://www.ine.pt/ | `Home → Resources (Services, Feeds and API´s) → API (Data Base)`|[INE Resources for API (Data Base)](https://www.ine.pt/xportal/xmain?xpid=INE&xpgid=ine_api_v2)|[Catalog API](https://www.ine.pt/ine/xml_indic.jsp?opc=1&varcd=0004167&lang=EN)<br><br>[Database API](https://www.ine.pt/ine/json_indicador/pindica.jsp?op=2&varcd=0008074&Dim1=S7A2015&Dim2=11&Dim3=3&lang=EN)<br><br>[Metadata API](https://www.ine.pt/ine/json_indicador/pindicaMeta.jsp?varcd=0001234&lang=EN)|   `JSON` `XML`|
| Climate Data Store|https://cds.climate.copernicus.eu/|`Home → User Guide → Get data programmatically (API service)`| [CDSAPI User Guide](https://cds.climate.copernicus.eu/how-to-api)|CDSAPI is a Python-based API client. Data requests must be made via Python using the `cdsapi` library.|       `GRIB` `NetCDF`|
| Copernicus Data Space Ecosystem| https://dataspace.copernicus.eu/ | `Home → Analysis → API` |[Copernicus Data Space Ecosystem Documentation Portal](https://documentation.dataspace.copernicus.eu/Home.html)|[Catalogue API (via OData)](https://catalogue.dataspace.copernicus.eu/odata/v1/Products?$filter=not%20(Collection/Name%20eq%20%27SENTINEL-2%27)%20and%20ContentDate/Start%20gt%202022-05-03T00:00:00.000Z%20and%20ContentDate/Start%20lt%202022-05-03T00:10:00.000Z&$orderby=ContentDate/Start&$top=100)|`JSON` `XML`
| WMO                            | https://worldweather.wmo.int/en/home.html |No official API available|
| Agri4Cast| https://agri4cast.jrc.ec.europa.eu/DataPortal/|No official API available|
| European Environment Agency    | https://www.eea.europa.eu/| No official API available; API under development

*Note.* JSON = JavaScript Object Notation; JSON-stat 2.0 = JSON-based statistical data exchange format; SDMX = Statistical Data and Metadata eXchange; SDMX-ML = SDMX XML-based message format; SDMX-CSV = SDMX comma-separated values format; TSV = tab-separated values; XML = extensible markup language; GRIB = GRIdded Binary (meteorological data format); NetCDF = network common data form. These formats are used by the APIs and data services listed in the table.

### 2. Use web scraping: Responses to Questions

#### 2.1. Develop a Web Scraping Exercise
1. How can I detect that a website has hidden data?
<p style="text-indent:0.5in;">
According to the European Commission (n.d), hidden data are data that are not easily visible to the human eye but can be seen by machines. Some websites can directly give you access to the data via an extension download. In this process, an extension to the webpage's URL can be added to access data. For example, adding .json to the URL can trigger a download of that page in JSON data format. You can also get data through data feeds by subscribing to news feeds across different websites (e.g., The New York Times RSS Feeds). Lastly, an advanced method of viewing hidden data on a website is to view the page source or use the Inspect Element Feature in the browser's Developer Tools.
</p>

2. When should I decide to do steps in web scraping manually vs. doing it everything automatically?
<p style="text-indent:0.5in;">
This depends on the complexity of the task and data to be downloaded. For example, if you are doing the web scraping for regular data collection (weather or environment information, game information, or market research), automated web scraping is more suitable. If you are doing a small task or just exploring or planning the workflow for scraping a website, manual web scraping is better.
</p>

3. What advantages and problems do I have with web scraping?
<p style="text-indent:0.5in;">
First, the primary advantage of web scraping is that it gives us access to hidden data on web pages that we can use in our projects or tasks. Second, large volumes of data can be collected automatically, saving time compared to manually copying the data. Third, web scraping is useful for monitoring systems because it can handle large datasets over long periods of time. Fourth, it is also flexible and can be adapted to various websites. Lastly, since web scraping can be performed with Python, which is free, it can be considered a cost-effective way to acquire data.
</p>
<p style="text-indent:0.5in;">
Web scraping also has its disadvantages. First, not all data can be scraped on any website. We should always read the website's terms of service to know its license. Second, the website's structure changes from time to time, so we should always check and make updates to our code. Third, the data scraped from the website may contain missing values or inconsistent formats and must be post-processed before use.
</p>
4. What are the differences in getting data between web scraping compared to API? Which approach do I prefer and why?
<p style="text-indent:0.5in;">
Web Scraping and APIs are completely different tools for acquiring data. In web scraping, we extract data directly from the website, while in APIs, we access data through predefined API URLs or endpoints, which are usually in JSON or XML format. Moreover, the data in web scraping is often unstructured or semi-structured and may require further data cleaning before it can be used. On the other hand, data from APIs is well-structured and standardized. In terms of legality, web scraping may violate terms of use if we forget to check the terms of service, while APIs are designed for data access and have clear information on the license and data usage. As a best practice, it is advisable to first determine whether an API is available for seamless data access. If no API exists, web scraping may be considered, provided that it is permitted by the website's terms of service.
</p>

#### 2.2 Plan a web scraping exercise
1. Can I do it legally? Why?
<p style="text-indent:0.5in;">
Yes, web scraping can be performed on this website. This is stipulated in the terms of service or imprint of the website under the data use declaration, which states that the data may be used for educational and research purposes. Commercial use may also be permitted, provided that prior approval is obtained from SASSCAL. For clarity and to ensure full compliance with data-use conditions, it is recommended to contact SASSCAL directly before conducting large-scale or automated data collection.
</p>

2. Which items of information (IDs, parameters, etc) are available in web scraping?
<p style="text-indent:0in;">
The following are the information that can be obtained in the website:
    
1. Weather Station Information
   1. Station ID (`loggerid_crit`)
   2. Country
   3. Latitude
   4. Longitude
   5. Altitude
   6. Date Installed
   7. First Data
   8. WMO No.
2. Weather Station Sensors and Parameters
    1. Temp-RH (Air and Surface Temperature, Relative Humidity)
    2. Wind (Wind Speed, Wind Direction)
    3. Radiation (Solar Radiation, Sun Hours, and Solar Radiation Energy)
    4. Soil Temperature
    5. Barometric Pressure
    6. Rain
    7. Leaf Wetness
    8. Data Logger
3. Weather Station Image
4. Weather Station Readings
    1. Hourly Readings (`date_crit_daily`)
    2. Daily Readings (`yrmth_crit`)
    3. Monthly Readings (`year_crit`)
</p>

### References Used
European Commission. (n.d.). Finding hidden data on the web (Module 12, co-01) [E-learning module]. data.europa.eu. Retrieved December 11, 2025, from https://data.europa.eu/elearning/en/module12/#/id/co-01

SASSCAL WeatherNet. (n.d.). Imprint. Retrieved December 14, 2025 from https://sasscalweathernet.org/imprint_we.php

