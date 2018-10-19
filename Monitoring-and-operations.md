## Monitoring using the live data API

[[The live data console]] is backed by an API that can be used to monitor WT1 status.

The API is available as a JSON REST API, on `ROOT_URL/internal/live`

**Sample API output**
```
{
   "lastRequests":[
      {
         "origAddress":"127.0.0.1",
         "visitorId":"33e9194bb83a40849150db7ecb735496",
         "sessionId":"f0948185c2bf463e8c6343fafe588578",
         "browserWidth":0,
         "browserHeight":0,
         "screenWidth":0,
         "screenHeight":0,
         "ua":"Jakarta Commons-HttpClient/3.1",
         "now":1360847085066,
         "eventParams":""
      },
      ... 
   ],
   "stats":{
      "receivedEvents":33192,
      "storage":{
         "name":"storage",
         "queuedEvents":33192,
         "lostInQueueEvents":0,
         "processedEvents":33192,
         "processFailedEvents":0
      },
      "handlers":[
         {
            "name":"h0",
            "queuedEvents":33192,
            "lostInQueueEvents":0,
            "processedEvents":33192,
            "processFailedEvents":0
         }
      ],
      "savedEvents":33112,
      "createdFiles":26,
      "savedEventsInputSize":5201994,
      "savedEventsGZippedSize":762111
   }
}
```

## The isAlive API
The web application exposes a health checking servlet suitable for use from a load balancer or supervision platform.

This API is available at address `ROOT_URL/isAlive`. Sending a GET request to this URL returns a HTTP code 200 (OK) with a body containing `Server is alive` when the web application is functioning correctly.

Additionally, if the `config.properties` configuration file contains a `maintenanceFile` parameter naming a local file, this API checks for existence of this file on every call, and if it exists returns instead a HTTP code 503 (Server unavailable) with a body containing `Server is under maintenance`.

This feature can be used to coordinate maintenance and rolling updates tasks when running a redundant web tracker environment using a load balancer, as follows:

* At installation time, add an entry `maintenanceFile=/tmp/wt1_maintenance` to the `config.properties` configuration file.
* Configure the load balancer to monitor each server health using URL `http://WT1_ROOT_URL/isAlive`
* Before carrying maintenance tasks on a server, create (touch) the file `/tmp/wt1_maintenance` on this server, and wait for the health-check period configured in the load balancer. As the isAlive API now returns code 503 (although the tracking API is still fully functional) the load-balancer will cease sending requests to this server, and existing requests will drain out.
* You can now stop this instance of the web tracker with no client impact, perform required maintenance tasks and restart it.
* Once the service is again up and running (as returned by the isAlive API or the live data API for example) remove the `/tmp/wt1_maintenance` file on this server.
* The load-balancer will start again sending requests to this server, and the same operation can now be performed on the other instance(s) of the web tracker.

## The flush API

The web application exposes an API to force a flush of the storage engine queue (events buffered in memory or stored in a temporary file on the storage backend).

This API is available at address `ROOT_URL/internal/flush`. Sending a POST request to this URL (with empty body) forces a flush of the storage engine queue and returns a HTTP 200 (OK) code upon success, or a HTTP error upon error.

This API can also be called through a **Flush** button on the live data console.