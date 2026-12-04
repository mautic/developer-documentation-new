.. vale off

Landing Pages
#############

.. vale on

Use this endpoint to manipulate and obtain details on Mautic's Landing Pages.

.. vale off

Permissions
***********

.. vale on

The Landing Pages API uses the ``page:pages`` permission set. Each endpoint requires the permissions listed in its section.

Mautic evaluates the ``own`` and ``other`` permissions against the User who created the Landing Page. The Landing Page's ``createdBy`` field determines ownership.

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - Permission
     - Description
   * - ``page:pages:viewown``
     - View Landing Pages created by the authenticated User
   * - ``page:pages:viewother``
     - View Landing Pages created by other Users
   * - ``page:pages:editown``
     - Edit Landing Pages created by the authenticated User
   * - ``page:pages:editother``
     - Edit Landing Pages created by other Users
   * - ``page:pages:create``
     - Create new Landing Pages
   * - ``page:pages:deleteown``
     - Delete Landing Pages created by the authenticated User
   * - ``page:pages:deleteother``
     - Delete Landing Pages created by other Users
   * - ``page:pages:publishown``
     - Set the availability of new Landing Pages and of Landing Pages created by the authenticated User
   * - ``page:pages:publishother``
     - Set the availability of Landing Pages created by other Users
   * - ``page:pages:full``
     - Full access to all Landing Page operations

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
   $pageApi  = $api->newApi("pages", $auth, $apiUrl);

.. vale off

Get Landing Page
****************

.. vale on

Retrieves an individual Landing Page.

.. code-block:: php

   <?php

   //...
   $page = $pageApi->get($id);

.. vale off

HTTP request
============

.. vale on

``GET /pages/ID``

**Required permissions:** ``page:pages:viewown`` or ``page:pages:viewother``

.. _get Landing Page response:

Response
========

* Returns ``200 OK`` when the request successfully retrieves the Landing Page.

.. code-block:: json

   {
       "page": {
           "isPublished": true,
           "dateAdded": "2026-12-04T09:12:45+00:00",
           "dateModified": "2026-12-04T09:12:45+00:00",
           "createdBy": 1,
           "createdByUser": "Admin Mautic",
           "modifiedBy": 1,
           "modifiedByUser": "Admin Mautic",
           "id": 3,
           "title": "Webinar registration",
           "alias": "webinar-registration",
           "category": {
               "createdByUser": "Admin Mautic",
               "modifiedByUser": "Admin Mautic",
               "id": 2,
               "title": "Events",
               "alias": "events",
               "description": null,
               "color": null,
               "bundle": "page"
           },
           "language": "en",
           "publishUp": null,
           "publishDown": null,
           "hits": 0,
           "uniqueHits": 0,
           "variantHits": 0,
           "revision": 1,
           "metaDescription": "Register for the product webinar",
           "redirectType": null,
           "redirectUrl": null,
           "isPreferenceCenter": null,
           "noIndex": null,
           "variantSettings": {
               "totalWeight": 10,
               "enableAbTest": false
           },
           "variantStartDate": null,
           "variantParent": null,
           "variantChildren": [],
           "translationParent": null,
           "translationChildren": [],
           "template": "blank",
           "customHtml": "<!DOCTYPE html><html><head><title>Webinar registration</title></head><body><h1>Register for the webinar</h1></body></html>",
           "projects": [
               {
                   "id": 1,
                   "name": "Events team"
               }
           ]
       }
   }

.. vale off

.. _get Landing Page properties:

Landing Page properties
-----------------------

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``isPublished``
     - boolean
     - Landing Page availability status
   * - ``dateAdded``
     - datetime
     - Landing Page creation date and time
   * - ``dateModified``
     - datetime
     - Landing Page last modification date and time
   * - ``createdBy``
     - integer
     - ID of the User who created the Landing Page
   * - ``createdByUser``
     - string
     - Name of the User who created the Landing Page
   * - ``modifiedBy``
     - integer
     - ID of the User who last modified the Landing Page
   * - ``modifiedByUser``
     - string
     - Name of the User who last modified the Landing Page
   * - ``id``
     - integer
     - ID of the Landing Page
   * - ``title``
     - string
     - Title of the Landing Page
   * - ``alias``
     - string
     - Alias used to generate the URL of the Landing Page
   * - ``category``
     - object/null
     - Category assigned to the Landing Page. ``null`` when the Landing Page has no Category
   * - ``language``
     - string
     - Language locale of the Landing Page, such as ``en``
   * - ``publishUp``
     - datetime/null
     - Activation date and time of the Landing Page
   * - ``publishDown``
     - datetime/null
     - Deactivation date and time of the Landing Page
   * - ``hits``
     - integer
     - **Read-only.** Total hit count of the Landing Page
   * - ``uniqueHits``
     - integer
     - **Read-only.** Unique hit count of the Landing Page
   * - ``variantHits``
     - integer
     - **Read-only.** Hit count since ``variantStartDate``
   * - ``revision``
     - integer
     - **Read-only.** Revision number of the Landing Page. Mautic increases it by one each time you edit the Landing Page
   * - ``metaDescription``
     - string/null
     - Meta description of the Landing Page
   * - ``redirectType``
     - string/null
     - HTTP status code that Mautic uses to redirect visitors when the Landing Page isn't available, such as ``"301"``. ``null`` when the Landing Page has no redirect
   * - ``redirectUrl``
     - string/null
     - URL that Mautic redirects visitors to when the Landing Page isn't available and ``redirectType`` is set
   * - ``isPreferenceCenter``
     - boolean/null
     - Preference center status - ``true`` when the Landing Page is a preference center page that Contacts open from the ``{unsubscribe_url}`` link in an Email. ``null`` when no request has set it
   * - ``noIndex``
     - boolean/null
     - Search indexing status - ``true`` when search engines don't index the Landing Page. ``null`` when no request has set it
   * - ``variantSettings``
     - object
     - A/B test settings. For an A/B test variant, the object holds ``weight`` and ``winnerCriteria``. For other Landing Pages, it holds ``totalWeight`` and ``enableAbTest``
   * - ``variantStartDate``
     - datetime/null
     - Date and time the A/B test began
   * - ``variantParent``
     - object/null
     - Parent Landing Page when this Landing Page is an A/B test variant
   * - ``variantChildren``
     - array
     - List of the Landing Pages that are A/B test variants of this Landing Page
   * - ``translationParent``
     - object/null
     - Parent Landing Page when this Landing Page is a translation
   * - ``translationChildren``
     - array
     - List of the Landing Pages that are translations of this Landing Page
   * - ``template``
     - string/null
     - Theme of the Landing Page. ``null`` when the Landing Page has no Theme
   * - ``customHtml``
     - string/null
     - HTML content of the Landing Page
   * - ``projects``
     - array
     - List of the Projects assigned to the Landing Page. Each Project has an ``id`` and a ``name``

.. vale on

.. vale off

List Landing Pages
******************

.. vale on

Retrieves a list of Landing Pages. The list contains only top-level Landing Pages. It doesn't include A/B test variants or translations, which you can find in the ``variantChildren`` and ``translationChildren`` properties of their parent Landing Page.

.. code-block:: php

   <?php

   //...
   $pages = $pageApi->getList($searchFilter, $start, $limit, $orderBy, $orderByDir, $publishedOnly, $minimal);

.. vale off

HTTP request
============

.. vale on

``GET /pages``

**Required permissions:** ``page:pages:viewown`` or ``page:pages:viewother``. With only ``page:pages:viewown``, the list contains only the Landing Pages that the authenticated User created.

Query parameters
----------------

.. list-table::
   :widths: 20 20 60
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``search``
     - string
     - String or search command to filter Landing Pages, such as ``webinar``, ``is:prefcenter``, or ``category:events``. Text without a command matches the ``title`` and ``alias`` properties
   * - ``start``
     - integer
     - Starting row for the returned Landing Pages - defaults to 0
   * - ``limit``
     - integer
     - Maximum number of Landing Pages to return - defaults to the list limit set in Mautic's Configuration
   * - ``orderBy``
     - string
     - Property to sort by, such as ``title`` or ``dateAdded``. Use the property name as the response shows it. Defaults to ``title``
   * - ``orderByDir``
     - string
     - Order direction - ``asc`` or ``desc``
   * - ``published``
     - boolean
     - Returns only Landing Pages whose ``isPublished`` value is ``true``
   * - ``minimal``
     - boolean
     - Returns only the ``id``, ``title``, ``alias``, ``category``, and ``isPublished`` properties of each Landing Page, plus the properties that record who created and modified it and when

Response
========

* Returns ``200 OK`` when the request successfully retrieves the Landing Pages list.

The following example shows the response to ``GET /pages?minimal=1``. Without ``minimal``, each Landing Page contains all the properties described in :ref:`Landing Page properties <get Landing Page properties>`.

.. code-block:: json

   {
       "total": 2,
       "pages": [
           {
               "isPublished": true,
               "dateAdded": "2026-12-04T09:15:30+00:00",
               "dateModified": "2026-12-04T09:15:30+00:00",
               "createdBy": 1,
               "createdByUser": "Admin Mautic",
               "modifiedBy": 1,
               "modifiedByUser": "Admin Mautic",
               "id": 4,
               "title": "Product launch",
               "alias": "product-launch",
               "category": null
           },
           {
               "isPublished": true,
               "dateAdded": "2026-12-04T09:12:45+00:00",
               "dateModified": "2026-12-04T09:12:45+00:00",
               "createdBy": 1,
               "createdByUser": "Admin Mautic",
               "modifiedBy": 1,
               "modifiedByUser": "Admin Mautic",
               "id": 3,
               "title": "Webinar registration",
               "alias": "webinar-registration",
               "category": {
                   "createdByUser": "Admin Mautic",
                   "modifiedByUser": "Admin Mautic",
                   "id": 2,
                   "title": "Events",
                   "alias": "events",
                   "description": null,
                   "color": null,
                   "bundle": "page"
               }
           }
       ]
   }

Properties
----------

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``total``
     - integer
     - Total count of Landing Pages that match the request
   * - ``pages``
     - array
     - List of Landing Pages

For the other properties, refer to :ref:`Landing Page properties <get Landing Page properties>`.

.. vale off

Create Landing Page
*******************

.. vale on

Creates a new Landing Page.

.. code-block:: php

   <?php

   $data = [
       'title'           => 'Webinar registration',    // Required
       'template'        => 'blank',
       'customHtml'      => '<!DOCTYPE html><html><head><title>Webinar registration</title></head><body><h1>Register for the webinar</h1></body></html>',
       'metaDescription' => 'Register for the product webinar',
       'category'        => 2,
       'isPublished'     => true,
   ];

   $page = $pageApi->create($data);

.. vale off

HTTP request
============

.. vale on

``POST /pages/new``

**Required permission:** ``page:pages:create``. To set ``isPublished``, ``publishUp``, or ``publishDown``, the request also requires ``page:pages:publishown``. Without it, Mautic creates the Landing Page with ``isPublished`` set to ``false`` and ignores ``publishUp`` and ``publishDown``.

.. _create Landing Page POST parameters:

POST parameters
---------------

.. vale off

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``title``
     - string
     - **Required.**

       Title of the Landing Page
   * - ``alias``
     - string
     - Alias used to generate the URL of the Landing Page. When you leave it out, Mautic generates the alias from ``title``. When another Landing Page uses the same alias, Mautic adds a number to the end of it
   * - ``template``
     - string
     - Theme of the Landing Page, such as ``blank``. The value must be a Theme that supports Landing Pages
   * - ``customHtml``
     - string
     - HTML content of the Landing Page
   * - ``isPublished``
     - boolean
     - Availability status - set to ``false`` to create the Landing Page as unavailable. Defaults to ``true``
   * - ``publishUp``
     - datetime
     - Activation date and time of the Landing Page
   * - ``publishDown``
     - datetime
     - Deactivation date and time of the Landing Page
   * - ``language``
     - string
     - Language locale of the Landing Page, such as ``en`` or ``de``. Defaults to ``en``
   * - ``category``
     - integer
     - ID of the Category to assign to the Landing Page
   * - ``metaDescription``
     - string
     - Meta description of the Landing Page
   * - ``headScript``
     - string
     - Script that Mautic adds to the ``<head>`` element of the Landing Page. The API doesn't return this property
   * - ``footerScript``
     - string
     - Script that Mautic adds before the closing ``</body>`` tag of the Landing Page. The API doesn't return this property
   * - ``redirectType``
     - integer
     - HTTP status code that Mautic uses to redirect visitors when the Landing Page isn't available - ``301``, ``302``, ``303``, ``307``, or ``308``. Requires ``redirectUrl``
   * - ``redirectUrl``
     - string
     - URL that Mautic redirects visitors to when the Landing Page isn't available. Required when ``redirectType`` is set
   * - ``isPreferenceCenter``
     - boolean
     - Preference center status - set to ``true`` to make the Landing Page a preference center page
   * - ``noIndex``
     - boolean
     - Search indexing status - set to ``true`` to stop search engines from indexing the Landing Page
   * - ``translationParent``
     - integer
     - ID of the Landing Page that this Landing Page is a translation of
   * - ``variantParent``
     - integer
     - ID of the Landing Page that this Landing Page is an A/B test variant of
   * - ``variantSettings``
     - object
     - A/B test settings when ``variantParent`` is set - ``weight``, the percentage of traffic that the variant receives, and ``winnerCriteria``, the criteria that decides the winning variant, such as ``page.dwelltime``
   * - ``projects``
     - array
     - IDs of the Projects to assign to the Landing Page. Requires the ``project:project:associate`` permission

.. vale on

Response
========

* Returns ``201 Created`` when the request successfully creates a Landing Page.
* Returns ``400 Bad Request`` when a parameter isn't valid, such as a missing ``title`` or a ``redirectType`` without ``redirectUrl``.

The response is a JSON object similar to :ref:`Get Landing Page <get Landing Page response>`.

Properties
----------

Refer to :ref:`Landing Page properties <get Landing Page properties>`.

.. vale off

Create batch Landing Pages
**************************

.. vale on

Creates multiple Landing Pages in a single request.

.. code-block:: php

   <?php

   $data = [
       [
           'title'      => 'Webinar registration',
           'template'   => 'blank',
           'customHtml' => '<!DOCTYPE html><html><body><h1>Register for the webinar</h1></body></html>',
       ],
       [
           'title'      => 'Product launch',
           'template'   => 'blank',
           'customHtml' => '<!DOCTYPE html><html><body><h1>Meet the new product</h1></body></html>',
       ],
   ];

   $pages = $pageApi->createBatch($data);

.. vale off

HTTP request
============

.. vale on

``POST /pages/batch/new``

**Required permission:** ``page:pages:create``. The availability properties follow the same rule as in :ref:`Create Landing Page <create Landing Page POST parameters>`.

POST parameters
---------------

Pass an array of Landing Page objects. Each object accepts the same parameters as those described in :ref:`Create Landing Page <create Landing Page POST parameters>`. Mautic creates a new Landing Page for each object, even when the object includes an ``id``.

Response
========

* Returns ``201 Created`` when the request completes. The ``statusCodes`` array holds the result for each Landing Page, in the order of the request.
* Each status code is ``201`` for a created Landing Page, or an error code such as ``400`` for a Landing Page that fails validation.

The response contains a ``pages`` array of Landing Page objects similar to :ref:`Get Landing Page <get Landing Page response>` and a ``statusCodes`` array. When any Landing Page in the batch fails, the response also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Landing Page properties <get Landing Page properties>`.

.. vale off

.. _edit Landing Page:

Edit Landing Page
*****************

.. vale on

Edits a Landing Page.

This operation supports ``PUT`` or ``PATCH`` depending on the desired behavior:

* ``PUT``: **full replacement**. The request creates a new Landing Page if the ID is missing. The new Landing Page gets the next available ID, not the ID in the URL. If the ID exists, the request clears all existing data and replaces it with the provided values. Fields you leave out of the request reset - for example, ``metaDescription`` becomes ``null`` and ``isPublished`` becomes ``false``.
* ``PATCH``: **partial update**. The request only updates field values based on the request data. The request fails when the Landing Page ID doesn't exist.

.. code-block:: php

   <?php

   $id   = 3;
   $data = [
       'title'           => 'Webinar registration - December',
       'metaDescription' => 'Register for the December product webinar',
       'publishDown'     => '2026-12-31 23:59:00',
   ];

   // Set to true to create a new Landing Page if ID 3 isn't found.
   // That sends a PUT request, which also requires title and language.
   $createIfNotFound = false;

   $page = $pageApi->edit($id, $data, $createIfNotFound);

.. vale off

HTTP request
============

.. vale on

* ``PUT /pages/ID/edit``: updates an existing Landing Page or creates a new one when the ID doesn't exist.
* ``PATCH /pages/ID/edit``: updates an existing Landing Page. The request fails when the ID doesn't exist.

**Required permissions:** ``page:pages:editown`` or ``page:pages:editother``. When ``PUT`` creates a new Landing Page, the request also requires ``page:pages:create``. To change ``isPublished``, ``publishUp``, or ``publishDown``, the request also requires ``page:pages:publishown`` for a Landing Page that the authenticated User created, or ``page:pages:publishother`` for one that another User created. Without it, Mautic ignores those properties.

POST parameters
---------------

Accepts the same parameters as those described in :ref:`Create Landing Page <create Landing Page POST parameters>`. All parameters are optional for ``PATCH``. A ``PUT`` request that updates an existing Landing Page must include ``title`` and ``language``. Without ``title``, the request fails with ``400 Bad Request``. Without ``language``, it fails with ``500 Internal Server Error``.

Response
========

* ``PUT``: returns ``200 OK`` when the request successfully updates the Landing Page or ``201 Created`` when the request creates a Landing Page.
* ``PATCH``: returns ``200 OK`` when the request successfully updates the Landing Page or ``404 Not Found`` error when the Landing Page ID doesn't exist.

The response is a JSON object similar to :ref:`Get Landing Page <get Landing Page response>`.

Properties
----------

Refer to :ref:`Landing Page properties <get Landing Page properties>`.

.. vale off

Edit batch Landing Pages
************************

.. vale on

Edits multiple Landing Pages in a single request. Like :ref:`Edit Landing Page <edit Landing Page>`, this operation supports ``PUT`` or ``PATCH``.

.. code-block:: php

   <?php

   $data = [
       [
           'id'              => 3,
           'metaDescription' => 'Register for the December product webinar',
       ],
       [
           'id'              => 4,
           'metaDescription' => 'Meet the new product at the launch event',
       ],
   ];

   // Set to true to create new Landing Pages for IDs that aren't found
   $createIfNotFound = false;

   $pages = $pageApi->editBatch($data, $createIfNotFound);

.. vale off

HTTP request
============

.. vale on

* ``PUT /pages/batch/edit``: updates existing Landing Pages or creates new ones when an ID doesn't exist.
* ``PATCH /pages/batch/edit``: updates existing Landing Pages. The request fails for each ID that doesn't exist.

**Required permissions:** ``page:pages:editown`` or ``page:pages:editother``. When ``PUT`` creates a new Landing Page, the request also requires ``page:pages:create``. The availability properties follow the same rule as in :ref:`Edit Landing Page <edit Landing Page>`.

POST parameters
---------------

Pass an array of Landing Page objects. Each object requires an ``id`` and accepts the same parameters as those described in :ref:`Edit Landing Page <edit Landing Page>`, including the ``title`` and ``language`` requirements for ``PUT``.

Send IDs that exist and IDs that don't in separate requests. When a batch mixes them, the request fails with ``500 Internal Server Error`` and Mautic doesn't change any Landing Page.

Response
========

* Returns ``200 OK`` when the request completes. The ``statusCodes`` array holds the result for each Landing Page, in the order of the request.
* Each status code is ``200`` for an updated Landing Page, ``201`` for a Landing Page that ``PUT`` created, or ``404`` for an ID that ``PATCH`` didn't find.

The response contains a ``pages`` array of Landing Page objects similar to :ref:`Get Landing Page <get Landing Page response>` and a ``statusCodes`` array. When any Landing Page in the batch fails, the response also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Landing Page properties <get Landing Page properties>`.

.. vale off

Delete Landing Page
*******************

.. vale on

Deletes a Landing Page.

.. code-block:: php

   <?php

   $page = $pageApi->delete($id);

.. vale off

HTTP request
============

.. vale on

``DELETE /pages/ID/delete``

**Required permissions:** ``page:pages:deleteown`` or ``page:pages:deleteother``

Response
========

* Returns ``200 OK`` when the request successfully deletes the Landing Page.

The response is a JSON object containing the data of the deleted Landing Page, similar to :ref:`Get Landing Page <get Landing Page response>`. The ``id`` in the response is ``null`` because the Landing Page no longer exists.

Properties
----------

Refer to :ref:`Landing Page properties <get Landing Page properties>`.

.. vale off

Delete batch Landing Pages
**************************

.. vale on

Deletes multiple Landing Pages in a single request.

.. code-block:: php

   <?php

   $ids   = [3, 4];
   $pages = $pageApi->deleteBatch($ids);

.. vale off

HTTP request
============

.. vale on

``DELETE /pages/batch/delete?ids=3,4``

**Required permissions:** ``page:pages:deleteown`` or ``page:pages:deleteother``

Query parameters
----------------

.. list-table::
   :widths: 20 20 60
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``ids``
     - string
     - **Required.**

       Comma-separated list of the IDs of the Landing Pages to delete

Response
========

* Returns ``200 OK`` when the request completes.
* Returns ``500 Internal Server Error`` when ``ids`` mixes IDs that exist and IDs that don't. Mautic doesn't delete any Landing Page.

The response contains a ``pages`` array with the data of the deleted Landing Pages, similar to :ref:`Get Landing Page <get Landing Page response>`. When the request can't delete a Landing Page, the response also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Landing Page properties <get Landing Page properties>`.
