The tool provides a pseudo-api with query parameters that allow manipulation of the page elements so that you can share
a search you made or implement a linked custom search from your own site/tool.

### Channel page

The following parameter(s) will work with just the channel page `/youtube-geofind/`

| Parameter | Accepted values |
| :---: | :--- |
| channels | string, comma separated list of channel url(s) or ids <br> e.g. <br>`UChirEOpgFCupRAk5etXqPaA` <br>`https://www.youtube.com/user/vicenews,https://www.youtube.com/channel/UChirEOpgFCupRAk5etXqPaA,https://www.youtube.com/user/thesamlivecast` |

Example(s)

- https://mattw.io/youtube-geofind/?channels=https%3A%2F%2Fwww.youtube.com%2Fchannel%2FUCYWJ32GJbOgtzU2uHh0OMCQ&doSearch=true

### Location & Topic pages

The following parameter(s) are shared by both the location `/youtube-geofind/location` and
topic `/youtube-geofind/topic` pages.

| Parameter | Accepted values |
| :---: | :--- |
| keywords | string, keywords exactly like you could put into YouTube search |
| sort | string, may only be one of the specified values that show in the select box in the page <br> One of these only: `date, rating, relevance, title,  viewCount` |
| relevanceLanguage | string, may only be one of the specified values that show in the select box in the page <br> Any ISO-639 language code that is available in the dropdown or `any`  |
| safeSearch | string, may only be one of the specified values that show in the select box in the page <br> One of these only: `strict, moderate, none` |
| duration | string, may only be one of the specified values that show in the select box in the page <br> One of these only: `any, short, medium, long`
| timeframe | string, may only be one of the specified values that show in the select box in the page <br> One of these only: `any, hour-1, hour-3, hour-6, hour-12, hour-24, day-7, day-30, day-90, day-365, custom` |
| start | RFC-3339 date-string of format yyyy-MM-ddThh:mm:ss. may only be used with timeframe=custom. must be before end date. <br> e.g. `2018-12-24`, `2021-01-03T00:10:25` |
| end | RFC-3339 date-string of format yyyy-MM-ddThh:mm:ss. may only be used with timeframe=custom. must be after start date. <br> e.g. `2018-12-26`, `2021-01-05T23:10:25` |
| pages | integer, may be  only be one of the specified values that show in the select box in the page <br> One of these only: `1, 2, 3, 4, 5` |
| live | boolean `true` or `false` |
| creativeCommons | boolean `true` or `false` |
| hd | boolean `true` or `false` |
| 3d | boolean `true` or `false` |

Example(s)

- https://mattw.io/youtube-geofind/topic?keywords=hurricane&doSearch=true

### Location page

The following parameter(s) will work with just the location page `/youtube-geofind/location`

| Parameter | Accepted values |
| :---: | :--- |
| location | string, comma separated latitude & longitude <br> e.g. `43.054098,-79.2281175` |
| ~~locationAddress~~ | ~~string, exactly like anything you could put into Google Maps <br> e.g. `the white house`~~ |
| radius | integer, may only be any value between `1` and `1000` |

Example(s)

- https://mattw.io/youtube-geofind/location?location=43.054098,-79.2281175&radius=2&doSearch=true
- ~~https://mattw.io/youtube-geofind/location?locationAddress=ohio&radius=1000&live=true&doSearch=true~~
- ~~https://mattw.io/youtube-geofind/location?locationAddress=the%20white%20house&radius=15&timeframe=day-30&doSearch=true~~
- ~~https://mattw.io/youtube-geofind/location?locationAddress=the%20white%20house&radius=15&timeframe=custom&start=2018-05-01&end=2018-05-14&doSearch=true~~
- ~~https://mattw.io/youtube-geofind/location?locationAddress=the%20white%20house&radius=15&timeframe=custom&start=2018-05-01T00:00:00&end=2018-05-14T23:59:59&doSearch=true~~

### All pages

This parameter is shared by all page types.

| Parameter | Accepted values |
| :---: | :--- |
| doSearch | boolean <br> `true` to click the page's submit button <br> `false` don't click submit, might as well just omit the parameter |

All of the examples above use this single parameter.
