## Summary

Most of this release is dedicated to the new (public) display mode. A read only, animated version of the map specifically for displaying on overhead (public) displays. This has not required any corresponding database changes, it has required the addition of a single new REST path of `/map/:map/region-type/:regionType/text-for-public-display`, this is paged with the `page` and `pageSize` values in the request body.

## Application Changes
### Public Display Mode

A new option has been added to the top menu to provide a display mode, which is reachable from the map. 
After clicking on *display* the user is presented with a dialog box with configuration options the first of which chooses preset or current map view. If a preset is used only the speed of animation speed can be selected by the user. If the current map view is used then additionally the start date for the animation and the visible window step & size can be configured. Sensible defaults have been provided.

Upon clicking 'Open' the user is presented with a new screen, this screen is not intended to be interactive, most interactions have been removed and the intention is to remove them all possible ones. The reason for the lack of interactions is that the display is animated and user interactions will clash with the animations.

The display screen has a selection of tweets, with the better tweets given priority. These scroll at a rate specified in the preferences. In the 'all' mode (see 'publicDisplayTweetScroll') it is a selection of the best tweets from the entire time window. In the 'window' mode it is a sorted set of tweets from the current displayed (rolling) time window.

To close the display screen and return to the 'map' view, the user should click on the top right `X` button.
 
Note the display screen is fully responsive and can be viewed at any resolution (down to mobile phones) and either portrait or landscape aspect.

## Configuration Changes

```
    exceedanceThreshold:             100,
    countThreshold:                  0,

    publicDisplayTweetScroll:        "all",
    publicDisplayTweetScrollRate:    3000,
    publicDisplayMaxTweets:          60,
    publicDisplayMaxTweetsRetrieved: 200,
```
The `exceedanceThreshold` is used for noise removal, all regions with an exceedance % exceeding this will be ignored, likewise all regions with a count that's less than the `countThreshold` will also be ignored.

The next four parameters are for public displays. 

The `publicDisplayTweetScroll` is how tweets should be scrolled through `all` will show a sample of the tweets from the entire time range (e.g. 3 days) for the display. Whereas `window` will show tweets for the current time window being displayed (e.g. 6 hours). The rate at which these tweets are scrolled in milliseconds is `publicDisplayTweetScrollRate`.

The maximum number of tweets to display in the `all` mode is determined by `publicDisplayMaxTweets`. These tweets are the best tweets from the first `publicDisplayMaxTweetsRetrieved` from the time window. So with the above settings 200 tweets are retrieved (max) and the best 60 are displayed. Increasing the retrieval size has a performance impact on the initial load. Note that if the number of actual tweets retrieved is less than `publicDisplayMaxTweets` then all but the blacklisted and 'potentially sensitive' tweets will be displayed.


## Testing

A new test for CSV downloading has been added, an extensive clear up of all tests has been performed. Tests are once again required for builds on the release branches. A bug had stopped failures from failing a build.

At present there are no specific tests for the public display, awaiting feature stability before starting on them.

## Issues Resolved

Create a version suitable for use in a display mode. customer enhancement #249 

Put the hazard name in the default csv filename enhancement internal #428

Add "today" and "yesterday" as options in the time window menu? customer enhancement #376 

Can the map show the time/date of last update somewhere customer enhancement #375

CSV Download Test internal testing #422

Support Snow Hazard customer enhancement #294

Also included in this release are enhancements to the integration tests, including the testing of CSV download files.

**Full Changelog**: https://github.com/socialsensingbot/frontend/compare/release/2.4.4...release/2.5