Dashboard widget data
#####################

Use these endpoints to retrieve the data behind Mautic's Dashboard widgets. By default, widgets return their data in the format that the :xref:`Chart.js` library uses. You can also request a raw format that's easier to process in your own code.

.. _dashboard widget data permissions:

.. vale off

Permissions
***********

.. vale on

The :ref:`List widget types response <list widget types response>` groups widget types by Mautic feature, such as ``Form Widgets``. The widgets in each group use the view permissions of that feature. When the User's Role grants only the ``viewown`` permission, the widgets limit their data to items that the User created.

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - Widget group
     - Permissions
   * - ``Asset Widgets``
     - ``asset:assets:viewown``, ``asset:assets:viewother``
   * - ``Campaign Widgets``
     - ``campaign:campaigns:viewown``, ``campaign:campaigns:viewother``
   * - ``Contact Widgets``
     - ``lead:leads:viewown``, ``lead:leads:viewother``
   * - ``Email Widgets``
     - ``email:emails:viewown``, ``email:emails:viewother``
   * - ``Form Widgets``
     - ``form:forms:viewown``, ``form:forms:viewother``
   * - ``Page Widgets``
     - ``page:pages:viewown``, ``page:pages:viewother``
   * - ``Point Widgets``
     - ``point:points:viewown``, ``point:points:viewother``
   * - ``Report Widgets``
     - ``report:reports:viewown``, ``report:reports:viewother``
   * - ``Stage Widgets``
     - ``stage:stages:viewown``, ``stage:stages:viewother``

The ``Core Widgets`` group uses no permissions.

Using the Mautic API library
****************************

.. vale off

You can interact with this API using the :xref:`Mautic API Library` as below, or the various HTTP endpoints described in this document.

.. vale on

.. code-block:: php

   <?php
   use Mautic\MauticApi;
   use Mautic\Auth\ApiAuth;

   // ...
   $initAuth = new ApiAuth();
   $auth     = $initAuth->newAuth($settings);
   $apiUrl   = "https://example.com";
   $api      = new MauticApi();
   $dataApi  = $api->newApi("data", $auth, $apiUrl);

.. note::

   The ``data`` context only reads data. Its ``create``, ``edit``, ``delete``, and ``getPublishedList`` methods return an error.

List widget types
*****************

Retrieves the widget types that you can request data for, grouped by Mautic feature.

.. code-block:: php

   <?php

   //...
   $types = $dataApi->getList();

.. vale off

HTTP request
============

.. vale on

``GET /data``

This endpoint doesn't require a permission. The response lists every widget type, whatever permissions the User's Role grants.

.. _list widget types response:

Response
========

* Returns ``200 OK`` when the request successfully retrieves the widget types.

.. code-block:: json

   {
       "success": 1,
       "types": {
           "Asset Widgets": {
               "asset.downloads.in.time": "Downloads in time",
               "unique.vs.repetitive.downloads": "Unique vs repetitive downloads",
               "popular.assets": "Popular assets",
               "created.assets": "Created assets"
           },
           "Campaign Widgets": {
               "events.in.time": "Events triggered in time",
               "leads.added.in.time": "Leads added in time"
           },
           "Core Widgets": {
               "recent.activity": "Recent Activity"
           },
           "Email Widgets": {
               "emails.best.hours": "Best email read hours ",
               "emails.in.time": "Emails in time",
               "sent.email.to.contacts": "Sent email to contacts",
               "most.hit.email.redirects": "Most hit email redirects",
               "ignored.vs.read.emails": "Ignored vs read",
               "upcoming.emails": "Upcoming emails",
               "most.sent.emails": "Most sent emails",
               "most.read.emails": "Most read emails",
               "created.emails": "Created emails",
               "device.granularity.email": "Devices for emails read"
           },
           "Form Widgets": {
               "submissions.in.time": "Submissions in time",
               "top.submission.referrers": "Top submission referrers",
               "top.submitters": "Top submitters",
               "created.forms": "Created forms"
           },
           "Contact Widgets": {
               "created.leads.in.time": "Created contacts in time",
               "anonymous.vs.identified.leads": "Anonymous vs identified contacts",
               "lead.lifetime": "Lifecycle",
               "map.of.leads": "Map",
               "top.lists": "Top segments",
               "segments.build.time": "Segments build time",
               "top.creators": "Top contact creators",
               "top.owners": "Top contact owners",
               "created.leads": "Created contacts"
           },
           "Page Widgets": {
               "page.hits.in.time": "Page visits in time",
               "unique.vs.returning.leads": "Unique vs returning visitors",
               "dwell.times": "Dwell times",
               "popular.pages": "Popular landing pages",
               "created.pages": "Created Landing pages",
               "device.granularity": "Device granularity"
           },
           "Point Widgets": {
               "points.in.time": "Points in time"
           },
           "Report Widgets": {
               "report": "Report Graph"
           },
           "Stage Widgets": {
               "stages.in.time": "Stages in time"
           }
       }
   }

.. _list widget types properties:

Properties
----------

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``success``
     - integer
     - ``1`` when the request succeeds
   * - ``types``
     - object
     - Widget types grouped by Mautic feature. Each key is a translated group name, such as ``Form Widgets``. Each value is an object that maps a widget type, such as ``submissions.in.time``, to its translated name

Get widget data
***************

Retrieves the data for one widget. Use a widget type from the :ref:`List widget types response <list widget types response>`.

.. code-block:: php

   <?php

   //...
   $data = $dataApi->get("submissions.in.time", [
       "dateFrom" => "2026-01-01",
       "dateTo"   => "2026-05-31",
       "timeUnit" => "m",
   ]);

.. vale off

HTTP request
============

.. vale on

``GET /data/TYPE?dateFrom=2026-01-01&dateTo=2026-05-31&timeUnit=m``

The view permissions of the widget group control which items the data covers. Refer to :ref:`Permissions <dashboard widget data permissions>`.

.. _get widget data query parameters:

Query parameters
----------------

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``dateFrom``
     - string
     - Start of the date range, in a format that PHP's ``DateTime`` class accepts, such as ``2026-01-01`` or ``2026-01-01 08:00:00``. Defaults to the current date and time
   * - ``dateTo``
     - string
     - End of the date range, in the same format as ``dateFrom``. Defaults to the current date and time
   * - ``timezone``
     - string
     - PHP timezone identifier, such as ``America/New_York``, for interpreting ``dateFrom`` and ``dateTo``
   * - ``timeUnit``
     - string
     - Time unit that groups time-based data - ``s`` for seconds, ``i`` for minutes, ``H`` for hours, ``d`` for days, ``W`` for weeks, ``m`` for months, or ``Y`` for years. Defaults to ``Y``
   * - ``dateFormat``
     - string
     - PHP date format for the labels of time-based charts, such as ``M Y``. Defaults to a format that matches ``timeUnit``
   * - ``dataFormat``
     - string
     - Set to ``raw`` to return the data in a raw format instead of the Chart.js format. Refer to :ref:`Raw data format <get widget data raw format>`
   * - ``limit``
     - integer
     - Maximum number of rows that a table widget returns
   * - ``height``
     - integer
     - Widget height in pixels. Defaults to ``300``. Chart widgets calculate ``chartHeight`` from this value
   * - ``cacheTimeout``
     - integer
     - Number of minutes that Mautic keeps the widget data in its cache. When omitted, the cached data expires after the time that the ``cache_lifetime`` configuration parameter sets - 86400 seconds by default
   * - ``filter``
     - array
     - Filters for the widget, such as ``filter[campaignId]=3``. Refer to :ref:`Widget-specific parameters <widget-specific parameters>`
   * - ``dataset``
     - array
     - Extra datasets for widgets that support them, such as ``dataset[]=opened``. Refer to :ref:`Widget-specific parameters <widget-specific parameters>`

.. _get widget data response:

Response
========

* Returns ``200 OK`` when the request successfully retrieves the widget data.
* Returns ``400 Bad Request`` when ``timeUnit`` isn't one of the supported time units.
* Returns ``404 Not Found`` when the widget type doesn't exist or the widget returns no data.

.. code-block:: json

   {
       "success": 1,
       "cached": false,
       "execution_time": 0.013428926467895508,
       "data": {
           "chartType": "line",
           "chartHeight": 220,
           "chartData": {
               "labels": [
                   "Jan 2026",
                   "Feb 2026",
                   "Mar 2026",
                   "Apr 2026",
                   "May 2026"
               ],
               "datasets": [
                   {
                       "label": "Submission Count",
                       "data": [12, 6, 0, 3, 9],
                       "backgroundColor": "rgba(78,93,157,0.1)",
                       "borderColor": "rgba(78,93,157,0.8)",
                       "pointHoverBackgroundColor": "rgba(78,93,157,1)",
                       "pointHoverBorderColor": "rgba(78,93,157,1)"
                   }
               ]
           }
       }
   }

.. _get widget data properties:

Properties
----------

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``success``
     - integer
     - ``1`` when the request succeeds
   * - ``cached``
     - boolean
     - ``true`` when Mautic returns the data from its cache
   * - ``execution_time``
     - number
     - Number of seconds Mautic took to build the response
   * - ``data``
     - object/array
     - Widget data. Chart widgets return ``chartType``, ``chartHeight``, and ``chartData``. Other widgets, such as table widgets, return the data that their Dashboard template uses
   * - ``data.chartType``
     - string
     - Chart type, such as ``line``, ``bar``, or ``pie``
   * - ``data.chartHeight``
     - integer
     - Chart height in pixels
   * - ``data.chartData``
     - object
     - Chart data with a ``labels`` array and a ``datasets`` array. Each dataset has a ``label``, a ``data`` array with one value for each label, and its colors

.. _get widget data raw format:

Raw data format
---------------

Add ``dataFormat=raw`` to the query to receive the data without the Chart.js structure. For a chart widget, ``data`` maps each dataset label to an object of chart labels and values. Table widgets that provide raw rows return those rows.

``GET /data/submissions.in.time?dateFrom=2026-01-01&dateTo=2026-05-31&timeUnit=m&dataFormat=raw``

.. code-block:: json

   {
       "success": 1,
       "cached": false,
       "execution_time": 0.005516052246094,
       "data": {
           "Submission Count": {
               "Jan 2026": 12,
               "Feb 2026": 6,
               "Mar 2026": 0,
               "Apr 2026": 3,
               "May 2026": 9
           }
       }
   }

.. _widget-specific parameters:

Widget-specific parameters
**************************

Some widget types accept more parameters in addition to the :ref:`query parameters <get widget data query parameters>` that every widget accepts.

``emails.in.time``
==================

Without a ``dataset`` parameter, the widget returns the sent Emails dataset. The widget accepts these parameters:

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``filter[companyId]``
     - integer
     - Only include Emails sent to Contacts in this Company
   * - ``filter[campaignId]``
     - integer
     - Only include Emails sent to Contacts in this Campaign
   * - ``filter[segmentId]``
     - integer
     - Only include Emails sent to Contacts in this Segment
   * - ``dataset[]``
     - string
     - Dataset to add to the response - ``sent``, ``opened``, ``failed``, ``clicked``, ``unsubscribed``, or ``bounced``. Repeat the parameter to add more than one dataset

The following request adds the opened and clicked datasets for Contacts in Campaign 3.

``GET /data/emails.in.time?dateFrom=2026-01-01&dateTo=2026-05-31&timeUnit=m&filter[campaignId]=3&dataset[]=opened&dataset[]=clicked``

``emails.best.hours``
=====================

Accepts the ``filter[companyId]``, ``filter[campaignId]``, and ``filter[segmentId]`` parameters of the ``emails.in.time`` widget. The hour labels use the 24-hour format unless you set ``filter[timeFormat]=12``.

``GET /data/emails.best.hours?dateFrom=2026-01-01&dateTo=2026-05-31&filter[segmentId]=2&filter[timeFormat]=12``

``sent.email.to.contacts`` and ``most.hit.email.redirects``
===========================================================

Both widgets accept the ``filter[companyId]``, ``filter[campaignId]``, and ``filter[segmentId]`` parameters of the ``emails.in.time`` widget. Set ``limit`` to control how many rows the widget returns.

``GET /data/sent.email.to.contacts?dateFrom=2026-01-01&dateTo=2026-05-31&filter[companyId]=5&limit=10``

``report``
==========

Returns a graph from a Report. Set ``filter[graph]`` to the Report ID and the graph name, separated by a colon. The response is ``404 Not Found`` when the Report doesn't exist, the User can't view it, or the Report doesn't include the graph.

``GET /data/report?dateFrom=2026-01-01&dateTo=2026-05-31&filter[graph]=4:mautic.form.graph.line.submissions``
