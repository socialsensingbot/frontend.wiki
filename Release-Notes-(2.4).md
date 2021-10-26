* Date range chooser in analytics to choose what time period to graph data over - mainly useful for the hourly queries. 
* Day/Hour choice in analytics. 
* Filter by Region uses the title not the id of a region when autocompleting.
* Filter by Region gets it's filter list from ref_geo_regions now. ref_geo_regions is the authoritative source of region data from now onwards.
* NUTS1, ISO Countries and UK Countries are now supported as region types.
* DB: Three different stored procedures are called, one every 5 mins, one every hour and one every day. They update the various materialized view tables so that we have quick current data, hourly 4 day window updates (for Twitter compliance) and daily complete refreshes (for new regions being added).
* DB: Event Scheduling is also now turned on (see above)
* DB:  mat_view_regions is now calculated using geographic function to compare the location in live_text with the boundary in ref_geo_regions
* DB: mat_view_days and mat_view_hours are additional tables which help query performance they contain all days and all hours respectively for which there exists data.
* DB: mat_view_timeseries_date and mat_view_timeseries_hour are now periodically updated to contain data to be used by the timeseries analytics graphs.
* DB: scheduled task also rebuilds the tables with OPTIMIZE TABLE every day 
* DB: internal_debug table stores the debug logging from stored procedures
* DB: the materialized views for the analytics timeseries now have a prefix in source_text which is the MD5 hash of source + ":" + hazard + ":" + region, boolean searches are now prefixed with something like +(5675675675de65ed76e cf45f765765f6f567f) which means that the text search should also match one of the hashes. This effectively creates a combined free text and field index 😄 
* TEST: All the tests have been reworked for a new end date (16th Sept) which has a little more data than the previous one.
* TEST: All tests have been fixed and several timing issues (especially in analytics) have been fixed.

* ISSUE: Region selection box on Analytics #310
* ISSUE: Empty Drop Downs #311
* ISSUE: Graph Menu #309
* ISSUE: Loading page #306