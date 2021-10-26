### App Changes
* Date range chooser in analytics to choose what time period to graph data over - mainly useful for the hourly queries. 
* Day/Hour choice in analytics. 
* Filter by Region uses the title not the id of a region when autocompleting.
* Filter by Region gets it's filter list from ref_geo_regions now. ref_geo_regions is the authoritative source of region data from now onwards.
* NUTS1, ISO Countries and UK Countries are now supported as region types.

### Database Changes
* DB: Three different stored procedures are called, one every 5 mins, one every hour and one every day. They update the various materialized view tables so that we have quick current data, hourly 4 day window updates (for Twitter compliance) and daily complete refreshes (for new regions being added).
* Event Scheduling is also now turned on (see above)
* mat_view_regions is now calculated using geographic function to compare the location in live_text with the boundary in ref_geo_regions
* mat_view_days and mat_view_hours are additional tables which help query performance they contain all days and all hours respectively for which there exists data.
* mat_view_timeseries_date and mat_view_timeseries_hour are now periodically updated to contain data to be used by the timeseries analytics graphs.
* Scheduled task also rebuilds the tables with OPTIMIZE TABLE every day 
* Internal_debug table stores the debug logging from stored procedures
* The materialized views for the analytics timeseries now have a prefix in source_text which is the MD5 hash of source + ":" + hazard + ":" + region, boolean searches are now prefixed with something like +(5675675675de65ed76e cf45f765765f6f567f) which means that the text search should also match one of the hashes. This effectively creates a combined free text and field index 😄 

### Test Changes

* All the tests have been reworked for a new end date (16th Sept) which has a little more data than the previous one.
* All tests have been fixed and several timing issues (especially in analytics) have been fixed.
* New test 13_url_state_through_components_spec.js added to deal with issues moving between the application parts and maintaining/shedding state as required.

### Issues resolved
* Region selection box on Analytics #310
* Empty Drop Downs #311
* Graph Menu #309
* Loading page #306
* PWS - 3.3 Add export function to save tweet data to local file. #248
* Create test for the EOC value, selected county and layer being passed between parts of the app. #337
* PWS - 3.2a - Display in local time t #251
* PWS - 3.3 Add export function to save tweet data to local file. #248


