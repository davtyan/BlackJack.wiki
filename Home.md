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
| UserToken | Hash of IP and UserAgent string |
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
| Domain | For adclient pings comes from the d param if available. For jwplayer6 pings, comes from the pu param if available. By default comes from the referrer URL. All domains are passed through the public suffix list |