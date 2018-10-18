# Tracking file format

The tracker creates gzipped files in CSV format.

The CSV format has the following properties:
* Encoding : UTF-8
* Separator: tab
* Quoting character : "
* Escape character : \
* 1 line of header, prefixed by #

### Default columns

The following columns are always generated, in the order given:

<table>
<thead>
<tr>
<th data-column="0">Name</th>
<th data-column="1">Data</th>
<th data-column="2">Notes</th>
</tr>
</thead>

<tbody>
<tr>
<td>server_ts</td>
<td>Timestamp (server-side) of the received events.</td>
<td>Format is yyyy/mm/dd-HH:mm:ss.SSS[](http://dd-HHmmss.SSS)</td>
</tr>

<tr>
<td>client_ts</td>
<td>Timestamp (client-side)</td>
<td>Timestamp sent by the API client.</td>
</tr>

<tr>
<td>client_addr</td>
<td>Address of the client (IPv4 or IPv6)</td>
<td>Determined by looking in order at the X-Forwarded-For header, the X-Real-IP header, or the HTTP client IP address on the network connection.</td>
</tr>

<tr>
<td>visitor_id</td>
<td>Visitor identifier</td>
<td>Value provided in the client request, or a unique id prefixed with 'Z' if none.</td>
</tr>

<tr>
<td>session_id</td>
<td>Session identifier</td>
<td>Value provided in the client request, or a unique id prefixed with 'Z' if none.</td>
</tr>

<tr>
<td>location</td>
<td>URL of the page on which the event was recorded</td>
<td>Referer header for pixel request, or page field for the JSON API.</td>
</tr>

<tr>
<td>referer</td>
<td>URL of the referer of the page on which the event was recorded</td>
<td>Might not be available if the JSON API was used</td>
</tr>

<tr>
<td>user-agent</td>
<td>User-Agent string of the event's browser</td>
<td>Might not be available if the JSON API was used</td>
</tr>

<tr>
<td>type</td>
<td>"Type" of the event:
*   "page", if the "trackPage" method was used
*   "event", if the "trackEvent" method was used
</td>
<td></td>
</tr>

<tr>
<td>visitor_params</td>
<td>Visitor-scope custom variables, if any.  
See [Custom variables](/display/WT1/Custom+variables) for details.
</td>
<td>
Custom variables are written in UTF-8 encoded, URL-escaped, query string form. Example:  
 param1=value1&param2=value2&param3=value%20with%20spaces
</td>
</tr>

<tr>
<td>session_params</td>

<td>Session-scope custom variables, if any.  
See [Custom variables](/display/WT1/Custom+variables) for more details.</td>

<td>Custom variables are written in UTF-8 encoded, URL-escaped, query string form. Example:  
param1=value1&param2=value2&param3=value%20with%20spaces</td>
</tr>

<tr>
<td>event_params</td>
<td>Event-scope custom variables, if any.  
See [Custom variables](/display/WT1/Custom+variables) for more details.
</td>
<td>Custom variables are written in UTF-8 encoded, URL-escaped, query string form. Example:  
param1=value1&param2=value2&param3=value%20with%20spaces</td>
</tr>

<tr>
<td>br_width</td>
<td>Width of the user's browser window</td>
<td>Might not be available if the JSON API was used</td>
</tr>

<tr>
<td>br_height</td>
<td>Height of the user's browser window</td>
<td>Might not be available if the JSON API was used</td>
</tr>

<tr>
<td>sc_width</td>
<td>Width of the user's screen</td>
<td>Might not be available if the JSON API was used</td>
</tr>

<tr>
<td>sc_height</td>
<td>Height of the user's screen</td>
<td>Might not be available if the JSON API was used</td>
</tr>

<tr>
<td>br_lang</td>
<td>Language of the user's browser</td>
<td>Might not be available if the JSON API was used</td>
</tr>

<tr>
<td>tz_off</td>
<td>TImezone offset of the user's browser, in minutes to UTC.

For example, in Paris (UTC+0100), tz_off value is -60</td>
<td>Might not be available if the JSON API was used</td>
</tr>

</tbody>
</table>

### Optional columns

The following columns are optionally generated, in the order given, depending on the configuration.


| Name                                | Data                                 | Notes                                                                                                                                                                                                                          |
|-------------------------------------|--------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `global_visitor_id`                 | Global visitor identifier            | Generated only if third-party cookie tracking is enabled. See [[Cookies usage]] for details.                                                                                                         |
| _Inlined visitor parameter names_   | _Inlined visitor parameter values_   | Each visitor-scope parameter named in the `inlinedVisitorParams` configuration parameter, if present, is extracted from the `visitor_params` column above and logged as an additional individual column, without URL-escaping. |
| _Inlined session parameter names_   | _Inlined session parameter values_   | Each session-scope parameter named in the `inlinedSessionParams` configuration parameter, if present, is extracted from the `session_params` column above and logged as an additional individual column, without URL-escaping. |
| _Inlined event parameter names_     | _Inlined event parameter values_     | Each event-scope parameter named in the `inlinedEventParams` configuration parameter, if present, is extracted from the `event_params` column above and logged as an additional individual column, without URL-escaping.       |