Welcome to the BlackJack wiki!

*Avro Schema for Ping contains the following fields*
***

| Name | Description |
| --- | --- |
| IP | IP Address from the referrer |
| DateGMTISO | UTC Date and Time |
| PingURL | Full contents of the URL sent as the ping |
| ReferrerURL | ReferrerURL |
| Path | Endpoint the ping hits |
| UserAgent | User Agent String |
| UrlParameters | Contains the full record in a map field - access via urlparameters["param"] |
| Date | Date of Ping normalized to Eastern Time YYYY-MM-DD |
| DateNYC | Date of Ping converted to Eastern Time YYYYMMDD |
| UserToken | Hash of IP and UserAgent string. |
| Browser | Browser Name |
| BrowserVersion | Browser Version |
| Device | Device Type, e.g., Desktop, Tablet, Phone, etc. |
| OS | Operating System of the Device |
| Country | Country Code (ISO 2 Character) from Maxmind |
| City | City Name from Maxmind |
| Geo | Country Code (ISO 2 Character) from Maxmind |
| NSFW | Not Safe For Work (true/false) |
| Ad | Ad video or not (true/false) |
| Bucket | Type of Ping - jwplayer6, clienta, adclient, aanbevolen, playerconfig, wordpress |
| Domain | For adclient pings comes from the d param if available. For jwplayer6 pings, comes from the pu param if available. By default comes from the referrer URL. All domains are passed through the public suffix list. |
| EditionType | The player edition (0=Free,1= Pro, 2=Premium, 3=Ads, 4=Invalid, 6=Enterprise, 7=Trial) |
| HostingType | The player hosting method. 1: LTV Hosted, 2: WordPress Hosted. Defaults block sample: jwplayer.defaults = {'ph': 1}; If jwplayer.defaults = ('ph': }; is not set, ping 0 (i.e. self-hosted). This is 0 for mobile SDK |
| AccountToken | Analytics Token - ID used by analytics systems |
| Event | Ping Event Type - dependent on the ping type |
| PageTitle | Title from the page the player is on |
| PageURL | URL of the page the player is on |
| Video Title | Video title supplied by the player |
| VideoURL | URL Video is served from |
| VideoToken | Hash of PageURL+PageTitle+VideoURL+VideoTitle |
| VideoID | Hash of VideoURL |
| MediaID | 8 character mediaID  |
| Interval | Same as TimeWatched, stored as a string |
| DailyDate | Date normalized to Eastern Time YYYY-MM-DD |
| MonthlyDate | Date normalized to just the Month and Year and to Eastern Time YYYY-MM |
| LiveDomains | This isn't used anywhere and is always 0 |
| AdImpressions | For adclient pings - 0 or 1 to indicate whether ad impression or not |
| Embeds | For jwplayer6 pings - 0 or 1 to indicate if embed event occurred (Event=e) |
| Plays | For jwplayer6 pings - 0 or 1 to indicate if embed play occurred (Event=s) |
| TimeWatched | For jwplayer6 pings - Time watched in seconds (Event=t) |
| Completes | For jwplayer6 pings - if video was watched to completion (0 or 1) (Event=t) |
| Viewers | For jwplayer6 pings - 0 or 1 to indicate if viewer watched (0 or 1) (Event=s) |
| USViewers | For jwplayer6 pings - 0 or 1 to indicate if US based viewer watched (0 or 1) (Event=s) |
| PercentageWatched | For jwplayer6 pings - based on length of video returns integer to calculate % watched (Event=t) |
| Player Version | Version of the player |
| RenderMode | (In JW7, this will always be 1) Player render mode, 1 is html5, 0 is flash. Empty for android SDK. |
| Raw | This is not set to anything currently |
| Slices | PercentageWatched stored as a map with PW as the key and the value as the count (1) |
| SDKPlatform | 0 = web, 1 = Android, 2 = iOS, 3 = Roku, 4 = Apple TV |
| ValidChecksum | Based on the checksum sent with the ping - The function returns 1 for valid pings and 2 for invalid pings. If the pingurl does not contain checksum (h) parameter or in case of error, the function returns 3. Also the default value for validchecksum is 0. |
| GeoNameID | Geoname ID from Maxmind (available only in GeoIP 2). A unique identifier for the network's location as specified by GeoNames database. This ID can be used to look up the location information in the
Location file. |
| Timezone | Timezone, stored as offset from UTC. The timezone is associated with the location and it is extracted from Maxmind in the form of "America/New_York". We then transform it to be number of hours offset (plus or minus). For example, ""America/New_York"" will be mapped to -5 normally and to -4 when DST is in effect in US. |
| Region | Extracted from maxmind and corresponds to subdivision in GeoIP2. This corresponds to Subdivisions which have been given ISO 3166-2 codes. For example, in the United States, maxmind only provides a single level of subdivision data, corresponding to US states. But for the United Kindgdom, maxmind may provide two levels.
The first level is the country (England, Scotland, Wales) or province (Norhtern Ireland). The second level may
be a county, a London borough, a unitary authority, council area, etc. |
