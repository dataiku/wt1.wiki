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
<td>`server_ts`</td>
<td>Timestamp (server-side) of the received events.</td>
<td>Format is `yyyy/mm/``dd-HH:mm:ss.SSS`[](http://dd-HHmmss.SSS)</td>
</tr>

<tr>
<td>`client_ts`</td>
<td>Timestamp (client-side)</td>
<td>Timestamp sent by the API client.</td>
</tr>

<tr>
<td>`client_addr`</td>
<td>Address of the client (IPv4 or IPv6)</td>
<td>Determined by looking in order at the `X-Forwarded-For` header, the `X-Real-IP` header, or the HTTP client IP address on the network connection.</td>
</tr>

<tr>
<td>`visitor_id`</td>
<td>Visitor identifier</td>
<td>Value provided in the client request, or a unique id prefixed with 'Z' if none.</td>
</tr>

<tr>
<td>`session_id`</td>
<td>Session identifier</td>
<td>Value provided in the client request, or a unique id prefixed with 'Z' if none.</td>
</tr>

<tr>
<td>`location`</td>
<td>URL of the page on which the event was recorded</td>
<td>`Referer` header for pixel request, or `page` field for the JSON API.</td>
</tr>

<tr>
<td>`referer`</td>
<td>URL of the referer of the page on which the event was recorded</td>
<td>Might not be available if the JSON API was used</td>
</tr>

<tr>
<td>`user-agent`</td>
<td>User-Agent string of the event's browser</td>
<td>Might not be available if the JSON API was used</td>
</tr>

<tr>
<td>`type`</td>
<td>"Type" of the event:
*   "page", if the "trackPage" method was used
*   "event", if the "trackEvent" method was used
</td>
<td></td>
</tr>

<tr>
<td>`visitor_params`</td>
<td>Visitor-scope custom variables, if any.  
See [Custom variables](/display/WT1/Custom+variables) for details.
</td>
<td>
Custom variables are written in UTF-8 encoded, URL-escaped, query string form. Example:  
 `param1=value1&param2=value2&param3=value%20with%20spaces`
</td>
</tr>

<tr>
<td>`session_params`</td>

<td>Session-scope custom variables, if any.  
See [Custom variables](/display/WT1/Custom+variables) for more details.</td>

<td>Custom variables are written in UTF-8 encoded, URL-escaped, query string form. Example:  
`param1=value1&param2=value2&param3=value%20with%20spaces`</td>
</tr>

<tr>
<td>`event_params`</td>
<td>Event-scope custom variables, if any.  
See [Custom variables](/display/WT1/Custom+variables) for more details.
</td>
<td>Custom variables are written in UTF-8 encoded, URL-escaped, query string form. Example:  
`param1=value1&param2=value2&param3=value%20with%20spaces`</td>
</tr>

<tr>
<td>`br_width`</td>
<td>Width of the user's browser window</td>
<td>Might not be available if the JSON API was used</td>
</tr>

<tr>
<td>`br_height`</td>
<td>Height of the user's browser window</td>
<td>Might not be available if the JSON API was used</td>
</tr>

<tr>
<td>`sc_width`</td>
<td>Width of the user's screen</td>
<td>Might not be available if the JSON API was used</td>
</tr>

<tr>

<td>`sc_height`</td>
<td>Height of the user's screen</td>
<td>Might not be available if the JSON API was used</td>
</tr>

<tr>
<td>`br_lang`</td>
<td>Language of the user's browser</td>
<td>Might not be available if the JSON API was used</td>
</tr>

<tr>
<td>`tz_off`</td>
<td>TImezone offset of the user's browser, in minutes to UTC.

For example, in Paris (UTC+0100), tz_off value is -60</td>
<td>Might not be available if the JSON API was used</td>
</tr>

</tbody>
</table>


##### Optional columns

The following columns are optionally generated, in the order given, depending on the configuration.

<div class="table-wrap">

<table class="confluenceTable tablesorter">

<thead>

<tr class="sortableHeader">

<th class="confluenceTh sortableHeader" data-column="0">

<div class="tablesorter-header-inner">Name</div>

</th>

<th class="confluenceTh sortableHeader" data-column="1">

<div class="tablesorter-header-inner">Data</div>

</th>

<th class="confluenceTh sortableHeader" data-column="2">

<div class="tablesorter-header-inner">Notes</div>

</th>

</tr>

</thead>

<tbody>

<tr>

<td class="confluenceTd">

<pre>global_visitor_id</pre>

</td>

<td class="confluenceTd">Global visitor identifier</td>

<td class="confluenceTd">Generated only if third-party cookie tracking is enabled.  
See [Cookies usage](/display/WT1/Cookies+usage) for details. </td>

</tr>

<tr>

<td class="confluenceTd">_Inlined visitor parameter names_</td>

<td class="confluenceTd">__Inlined visitor parameter_ values_</td>

<td class="confluenceTd">Each visitor-scope parameter named in the `inlinedVisitorParams` configuration parameter, if present, is extracted from the `visitor_params` column above and logged as an additional individual column, without URL-escaping.</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">_Inlined session parameter _names__</td>

<td colspan="1" class="confluenceTd">__Inlined session parameter_ values_</td>

<td colspan="1" class="confluenceTd"><span>Each session-scope parameter named in the</span> `inlinedSessionParams` <span>configuration parameter, if present, is extracted from the</span> `session_params` <span>column above and logged as an additional individual column, without URL-escaping.</span></td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">_Inlined event _parameter _names___</td>

<td colspan="1" class="confluenceTd">__Inlined event _parameter__ values_</td>

<td colspan="1" class="confluenceTd"><span>Each event-scope parameter named in the</span> `inlinedEventParams` <span>configuration parameter, if present, is extracted from the</span> `event_params` <span>column above and logged as an additional individual column, without URL-escaping.</span></td>

</tr>

</tbody>

</table>

</div>