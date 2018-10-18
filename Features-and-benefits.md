WT1 is an event tracker

## Open system, full data access

We strongly believe that data collection and data analysis are problems that need to be separated.

WT1 provides you with a full access to the raw data, using simple formats.  
The data is not aggregated in preformatted reports, it can therefore be analysed using various tools, and different analysis can be made with little hassle.

## Built for performance

WT1 was built with high performance in mind. A single node (8 cores, 4 GB RAM, single hard-drive) can easily handle more than 20'000 tracking events per second.

For web tracking, the client-side code provides fully asynchronous tracking

## Simple architecture, easy integration

Deploying and monitoring WT1 is very simple. Unlike some systems that require several machines and application servers, WT1 can be deployed as a single Java application server.  
The tracking backend does not depend on any database for operation and instead uses simple flat files.  
HA setups are also very simple as the system is designed to be stateless

On the other hand, pluggable handlers make it easy to integrate the tracking events into standard entreprise systems like message queues. Messages are typically available with a very low latency after they are received (a few ms).

## Administrator tools

WT1 provides administrator with builtin monitoring probes, allowing easy integration in standard monitoring tools like Nagios or RRD-based ones like Cacti.

The monitoring probes can even perform some simple business calculations, allowing business users to have a real-time view of business indicators (current number of active visitors, revenue per hour, ...)

## Highly customizable tracking

WT1 provides web developers and data scientists with advanced tracking features. We recognize that all websites have specific requirements, and the tracker gives you a high freedom to define your custom variables.

WT1 features:

*   Unlimited number of custom variables
*   Page-scoped, visit-scoped and visitor-scoped variables.

For more information, please see the concepts page.

## Developer tools

When managing a complex website, with many tracked events and variables, it is complex to ensure that your tracking is working as expected.

Website developers are often forced to rely on their browser's network inspection tools (Firebug, ...) to analyse the outgoing tracking requests and ensure that all parameters are correct, even if these parameters are encoded.

WT1 server provides application developers with a "live view" console displaying the last received events, with all available details. By simply watching the console, they can be sure that all of their data is correctly recorded.

## Multi-platform and open API

A few years ago, tracking was all about Web pages, that were the only source of user events. Nowadays, mobile applications are quickly becoming major channels.

In addition to the standard Javascript-based tracking, WT1 provides:

*   A fully documented JSON REST API allowing users to easily plug custom tracking from any language or application;
*   An iOS library for easy integration of tracking into an iPhone or iPad application. The library is designed to be battery-friendly, handles asynchronous tracking and automatic retry to accomodate the difficult network conditions of mobile devices.
