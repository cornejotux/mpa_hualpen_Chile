
## Costa Rica VMS dataset
Downloaded date: Aug 20 2025 15:39 UTC
API Dataset versions: public-costa-rica-fishing-effort:v20211126

### Description
Description pending

Filters:  timestamp >= parseDateTimeBestEffort('2024-01-01T00:00:00.000Z') and timestamp < parseDateTimeBestEffort('2025-01-01T00:00:00.000Z')
Group by: vessel_id
Temporal resolution: monthly (data is grouped by vessel_id and summarized by month)
Spatial aggregation: true


### Columns

* Time Range: The data format depends on the temporal resolution, for monthly (YYYY-MM), for daily (YYYY-MM-DD), for yearly (YYYY) and for entire the date-range query param value.
* vessel_id: A unique vessel identity developed for internal use by Global Fishing Watch and API (Application Programming Interfaces) users, that combines available vessel identifiers such as name, callsign, and Maritime Mobile Service Identity (MMSI) in order to identify vessels that may not consistently transmit AIS, or the same identifiers on AIS, over time. .
* Vessel IDs: Number of different vessel ids.
* Entry timestamp: Timestamp when the vessel acceded to the region.
* Exit timestamp: Timestamp when the vessel exited of the region.
A unique vessel identity developed for internal use by Global Fishing Watch and API (Application Programming Interfaces) users, that combines available vessel identifiers such as name, callsign, and Maritime Mobile Service Identity (MMSI) in order to identify vessels that may not consistently transmit AIS, or the same identifiers on AIS, over time. .
* Apparent Fishing Hours: Hours that the vessel associated with this vessel_id was fishing in the grid cell over the selected time range


## License
Unless otherwise stated, Global Fishing Watch data is licensed under a Creative Commons Attribution-ShareAlike 4.0 International license and code under an Apache 2.0 license.

For additional information about:
these results, see the associated journal article: D.A. Kroodsma, J. Mayorga, T. Hochberg, N.A. Miller, K. Boerder, F. Ferretti, A. Wilson, B. Bergman, T.D. White, B.A. Block, P. Woods, B. Sullivan, C. Costello, and B. Worm. "Tracking the global footprint of fisheries." Science 361.6378 (2018). http://science.sciencemag.org/content/359/6378/904 
Data caveats and details: https://globalfishingwatch.org/dataset-and-code-fishing-effort/ 
	
## Suggested Citation

Global Fishing Watch. 2022, updated daily. Vessel apparent fishing effort v20211126, [Jan 01 2024 00:00 UTC Jan 01 2025 00:00 UTC]. Data set accessed 2025-08-20 at https://globalfishingwatch.org/map

