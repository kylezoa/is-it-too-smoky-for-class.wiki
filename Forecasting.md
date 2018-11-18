# Ideas
At a point of interest, take a radius (say 200 miles), and gather all 
* actual and historical meteorological (wind, temperature, RH, barometric pressure),
  * [NOAA ASOS](https://www.ncdc.noaa.gov/data-access/land-based-station-data/land-based-datasets/automated-surface-observing-system-asos)
  * [NOAA NCEI](https://www.ncdc.noaa.gov/data-access/land-based-station-data/land-based-datasets)
* air quality data, 
  * [EPA AQS](https://aqs.epa.gov/aqsweb/documents/ramltohtml.html)
  * [EPA Airnow](https://airnow.zendesk.com/hc/en-us)
  * [World Air Quality Index](http://aqicn.org/api/)
* forecasted weather data, 
  * [NAM CONUS](http://www.nco.ncep.noaa.gov/pmb/products/nam/) 
  * [DarkSky](https://darksky.net/dev)
  * [Windy](https://api4.windy.com/)
* [MODIS](https://modis.gsfc.nasa.gov/data/dataprod/mod14.php)/[VIIRS](https://viirsland.gsfc.nasa.gov/Products/NASA/NASAprod.html) [fire anomalies](https://earthdata.nasa.gov/earth-observation-data/near-real-time/firms/active-fire-data),

as features with a dependent variable as next day's average AQI.

The output of such a model would be a one-day forecast that would outperform the EPA forecast model for PM<sub>2.5</sub>.