This page details all functions of the _wt1Q Javascript API
* [trackPage](#trackPage)
* [trackEvent](#trackEvent)
* [setVisitorParam](#setVisitorParam)
* delVisitorParam
* clearVisitorParams
* setSessionParam
* delSessionParam
* clearSessionParams
* setSizeCapture

## trackPage
Tracks the view of a page.

Takes an optional argument (Javascript object) to set custom variables for the page view.
```javascript
/* Without custom variables */
_wt1Q.push(["trackPage"]);
 
/* With event-scoped custom variables */
_wt1Q.push(["trackPage", { "myvar" : "myvalue", "myvar2" : "myvalue2" }]);
```

## trackEvent
Tracks a custom event on the page. This method can be called from any Javascript code.

Takes an optional argument (Javascript object) to set custom variables for the event.
```javascript
/* Without custom variables */
_wt1Q.push(["trackEvent"]);
 
/* With event-scoped custom variables */
_wt1Q.push(["trackEvent", { "myvar" : "myvalue", "myvar2" : "myvalue2" }]);
```