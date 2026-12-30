Dynamic Content
###############

Use this endpoint to manipulate and obtain details on Mautic's Dynamic Content.

A Dynamic Content item is either Campaign-based or filter-based. A Campaign delivers Campaign-based content to its Contacts. Filter-based content fills a named slot on your website for the Contacts who match the item's filters. The ``isCampaignBased`` property sets the kind of item.

.. vale off

Permissions
***********

.. vale on

The Dynamic Content API uses the ``dynamiccontent:dynamiccontents`` permission set. Each endpoint requires the permissions listed in its section.

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - Permission
     - Description
   * - ``dynamiccontent:dynamiccontents:viewown``
     - View Dynamic Content items created by the authenticated User
   * - ``dynamiccontent:dynamiccontents:viewother``
     - View Dynamic Content items created by other Users
   * - ``dynamiccontent:dynamiccontents:editown``
     - Edit Dynamic Content items created by the authenticated User
   * - ``dynamiccontent:dynamiccontents:editother``
     - Edit Dynamic Content items created by other Users
   * - ``dynamiccontent:dynamiccontents:create``
     - Create new Dynamic Content items
   * - ``dynamiccontent:dynamiccontents:deleteown``
     - Delete Dynamic Content items created by the authenticated User
   * - ``dynamiccontent:dynamiccontents:deleteother``
     - Delete Dynamic Content items created by other Users
   * - ``dynamiccontent:dynamiccontents:publishown``
     - Set the availability of Dynamic Content items created by the authenticated User
   * - ``dynamiccontent:dynamiccontents:publishother``
     - Set the availability of Dynamic Content items created by other Users
   * - ``dynamiccontent:dynamiccontents:full``
     - Full access to all Dynamic Content operations

Mautic evaluates the ``own`` and ``other`` permissions against the User who created the Dynamic Content item. A User with ``viewown`` but not ``viewother`` sees only their own items in the list.

To set ``isPublished``, ``publishUp``, or ``publishDown``, the User also needs ``publishown`` or ``publishother``. Without them, Mautic creates new items as unavailable and ignores those parameters when you edit an item.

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
   $initAuth          = new ApiAuth();
   $auth              = $initAuth->newAuth($settings);
   $apiUrl            = "https://example.com";
   $api               = new MauticApi();
   $dynamicContentApi = $api->newApi("dynamicContents", $auth, $apiUrl);

.. vale off

Get Dynamic Content
*******************

.. vale on

Retrieves an individual Dynamic Content item.

.. code-block:: php

   <?php

   //...
   $dynamicContent = $dynamicContentApi->get($id);

.. vale off

HTTP request
============

.. vale on

``GET /dynamiccontents/ID``

**Required permissions:** ``dynamiccontent:dynamiccontents:viewown`` or ``dynamiccontent:dynamiccontents:viewother``

.. _get Dynamic Content response:

Response
========

* Returns ``200 OK`` when the request successfully retrieves the Dynamic Content item.
* Returns ``404 Not Found`` when the Dynamic Content ID doesn't exist.

.. code-block:: json

   {
       "dynamicContent": {
           "id": 6,
           "name": "Spring sale banner",
           "category": {
               "id": 2,
               "title": "Website banners",
               "alias": "website-banners",
               "description": null,
               "color": "4e5d9d",
               "bundle": "dynamicContent"
           },
           "type": "html",
           "publishUp": "2027-03-01T08:00:00+00:00",
           "publishDown": "2027-03-31T23:59:00+00:00",
           "sentCount": 0,
           "variantParent": null,
           "variantChildren": [],
           "content": "Save 20% on all plans this spring.",
           "utmTags": {
               "utmSource": "mautic",
               "utmMedium": "web",
               "utmCampaign": "spring-sale",
               "utmContent": "banner"
           },
           "filters": [],
           "isCampaignBased": true,
           "slotName": "",
           "projects": [
               {
                   "id": 2,
                   "name": "Spring campaign"
               }
           ]
       }
   }

.. _get Dynamic Content properties:

Dynamic Content properties
--------------------------

The response doesn't include ``description``, ``isPublished``, ``language``, or ``translationParent``, even when you set them in a request.

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``id``
     - integer
     - ID of the Dynamic Content item
   * - ``name``
     - string
     - Name of the Dynamic Content item
   * - ``category``
     - object/null
     - Category assigned to the Dynamic Content item, with its ``id``, ``title``, ``alias``, ``description``, ``color``, and ``bundle``. ``null`` when the item has no Category
   * - ``type``
     - string
     - Content type - ``html`` or ``text``
   * - ``publishUp``
     - datetime/null
     - Date and time when the Dynamic Content item becomes available
   * - ``publishDown``
     - datetime/null
     - Date and time when the Dynamic Content item stops being available
   * - ``sentCount``
     - integer
     - **Read-only.** Number of times Mautic delivered the Dynamic Content item
   * - ``variantParent``
     - object/null
     - **Read-only.** Parent Dynamic Content item when this item is a variant
   * - ``variantChildren``
     - array
     - **Read-only.** Dynamic Content items that are variants of this item
   * - ``content``
     - string/null
     - Content that Mautic delivers to the Contact
   * - ``utmTags``
     - object
     - UTM tags that Mautic adds to the tracked links in the content - ``utmSource``, ``utmMedium``, ``utmCampaign``, and ``utmContent``. Each value is ``null`` when not set
   * - ``filters``
     - array
     - Contact filters for a filter-based item. Empty for a Campaign-based item. Refer to :ref:`Filter properties <Dynamic Content filter properties>`
   * - ``isCampaignBased``
     - boolean
     - ``true`` for a Campaign-based item, ``false`` for a filter-based item
   * - ``slotName``
     - string/null
     - Name of the slot that a filter-based item fills. An empty string for a Campaign-based item
   * - ``projects``
     - array
     - Projects that the Dynamic Content item belongs to, each with its ``id`` and ``name``

.. _Dynamic Content filter properties:

Filter properties
-----------------

Each object in ``filters`` has these properties:

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``glue``
     - string
     - Connection to the previous filter - ``and`` or ``or``
   * - ``object``
     - string
     - Object that the field belongs to, such as ``lead`` for a Contact field
   * - ``field``
     - string
     - Alias of the field to compare, such as ``country``
   * - ``type``
     - string
     - Data type of the field, such as ``text`` or ``country``
   * - ``operator``
     - string
     - Comparison operator, such as ``=``, ``!=``, or ``empty``. Refer to :ref:`common operators` for details
   * - ``filter``
     - string/array
     - Value to compare the field against
   * - ``display``
     - string/null
     - Display label for the filter value. ``null`` for most fields

.. vale off

List Dynamic Content items
**************************

.. vale on

Retrieves a list of Dynamic Content items.

.. code-block:: php

   <?php
   // ...

   $dynamicContents = $dynamicContentApi->getList($searchFilter, $start, $limit, $orderBy, $orderByDir, $publishedOnly, $minimal);

.. vale off

HTTP request
============

.. vale on

``GET /dynamiccontents``

**Required permissions:** ``dynamiccontent:dynamiccontents:viewown`` or ``dynamiccontent:dynamiccontents:viewother``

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
     - String or search command to filter Dynamic Content items, such as ``is:mine`` or ``category:website-banners``
   * - ``start``
     - integer
     - Starting row for the returned items - defaults to 0
   * - ``limit``
     - integer
     - Maximum number of items to return - defaults to the list limit set in Mautic's Configuration
   * - ``orderBy``
     - string
     - Property to sort by, in camel case, such as ``name``, ``publishUp``, or ``dateAdded``. Defaults to ``name``
   * - ``orderByDir``
     - string
     - Order direction - ``asc`` or ``desc``
   * - ``published``
     - boolean
     - Returns only Dynamic Content items whose ``isPublished`` value is ``true``
   * - ``minimal``
     - boolean
     - Returns only the ``id``, ``name``, ``category``, and ``type`` of each item

Response
========

* Returns ``200 OK`` when the request successfully retrieves the Dynamic Content list.

.. code-block:: json

   {
       "total": 2,
       "dynamicContents": {
           "5": {
               "id": 5,
               "name": "Homepage banner - France",
               "category": null,
               "type": "text",
               "publishUp": null,
               "publishDown": null,
               "sentCount": 0,
               "variantParent": null,
               "variantChildren": [],
               "content": "Bonjour",
               "utmTags": {
                   "utmSource": null,
                   "utmMedium": null,
                   "utmCampaign": null,
                   "utmContent": null
               },
               "filters": [
                   {
                       "glue": "and",
                       "field": "country",
                       "object": "lead",
                       "type": "country",
                       "filter": "France",
                       "display": null,
                       "operator": "="
                   }
               ],
               "isCampaignBased": false,
               "slotName": "homepage-banner",
               "projects": []
           },
           "6": {
               "id": 6,
               "name": "Spring sale banner",
               "category": {
                   "id": 2,
                   "title": "Website banners",
                   "alias": "website-banners",
                   "description": null,
                   "color": "4e5d9d",
                   "bundle": "dynamicContent"
               },
               "type": "html",
               "publishUp": "2027-03-01T08:00:00+00:00",
               "publishDown": "2027-03-31T23:59:00+00:00",
               "sentCount": 0,
               "variantParent": null,
               "variantChildren": [],
               "content": "Save 20% on all plans this spring.",
               "utmTags": {
                   "utmSource": "mautic",
                   "utmMedium": "web",
                   "utmCampaign": "spring-sale",
                   "utmContent": "banner"
               },
               "filters": [],
               "isCampaignBased": true,
               "slotName": "",
               "projects": [
                   {
                       "id": 2,
                       "name": "Spring campaign"
                   }
               ]
           }
       }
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
     - Total count of Dynamic Content items that match the request
   * - ``dynamicContents``
     - object
     - Dynamic Content items, keyed by ID

For the other properties, refer to :ref:`Dynamic Content properties <get Dynamic Content properties>`.

.. vale off

Create Dynamic Content
**********************

.. vale on

Creates a new Dynamic Content item.

.. code-block:: php

   <?php

   $data = [
       'name'        => 'Spring sale banner',          // Required
       'description' => 'Banner for the spring sale Campaign',
       'category'    => 2,
       'content'     => 'Save 20% on all plans this spring.',
       'publishUp'   => '2027-03-01 08:00:00',
       'publishDown' => '2027-03-31 23:59:00',
       'utmTags'     => [
           'utmSource'   => 'mautic',
           'utmMedium'   => 'web',
           'utmCampaign' => 'spring-sale',
           'utmContent'  => 'banner',
       ],
       'projects'    => [2],
   ];

   $dynamicContent = $dynamicContentApi->create($data);

To create a filter-based item, set ``isCampaignBased`` to ``false`` and include ``slotName`` and at least one filter:

.. code-block:: php

   <?php

   $data = [
       'name'            => 'Homepage banner - France',
       'type'            => 'text',
       'isCampaignBased' => false,
       'slotName'        => 'homepage-banner',
       'content'         => 'Bonjour',
       'filters'         => [
           [
               'glue'     => 'and',
               'object'   => 'lead',
               'field'    => 'country',
               'type'     => 'country',
               'operator' => '=',
               'filter'   => 'France',
           ],
       ],
   ];

   $dynamicContent = $dynamicContentApi->create($data);

.. vale off

HTTP request
============

.. vale on

``POST /dynamiccontents/new``

**Required permission:** ``dynamiccontent:dynamiccontents:create``

.. _create Dynamic Content POST parameters:

POST parameters
---------------

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``name``
     - string
     - **Required.**

       Name of the Dynamic Content item
   * - ``description``
     - string
     - Description of the Dynamic Content item
   * - ``type``
     - string
     - Content type - ``html`` or ``text``. Defaults to ``html``. All filter-based items that share a ``slotName`` must have the same ``type``
   * - ``content``
     - string
     - Content that Mautic delivers to the Contact. Mautic removes HTML tags from ``content`` that you send through the API and saves only the text, even when ``type`` is ``html``. The content can't contain a Dynamic Content token
   * - ``isCampaignBased``
     - boolean
     - Set to ``false`` to create a filter-based item. Defaults to ``true``
   * - ``slotName``
     - string
     - Name of the slot that the item fills. Required when ``isCampaignBased`` is ``false``. Mautic clears it for a Campaign-based item
   * - ``filters``
     - array
     - Contact filters, as described in :ref:`Filter properties <Dynamic Content filter properties>`. A filter-based item needs at least one filter
   * - ``isPublished``
     - boolean
     - Availability of the Dynamic Content item. Defaults to ``true``
   * - ``publishUp``
     - datetime
     - Date and time when the Dynamic Content item becomes available, such as ``2027-03-01 08:00:00``
   * - ``publishDown``
     - datetime
     - Date and time when the Dynamic Content item stops being available
   * - ``category``
     - integer
     - ID of the Category to assign
   * - ``utmTags``
     - object
     - UTM tags to add to the tracked links in the content. Accepts ``utmSource``, ``utmMedium``, ``utmCampaign``, and ``utmContent``
   * - ``language``
     - string
     - Language code of the content, such as ``fr``. Defaults to ``en``
   * - ``translationParent``
     - integer
     - ID of the Dynamic Content item that this item translates
   * - ``projects``
     - array
     - IDs of the Projects to assign. Mautic ignores this parameter unless the User has the ``project:project:associate`` permission

Response
========

* Returns ``201 Created`` when the request successfully creates a Dynamic Content item.
* Returns ``400 Bad Request`` when a parameter is invalid, such as a missing ``name`` or a filter-based item without ``slotName`` or filters. The ``errors`` array describes each problem.

The response is a JSON object similar to :ref:`Get Dynamic Content <get Dynamic Content response>`.

Properties
----------

Refer to :ref:`Dynamic Content properties <get Dynamic Content properties>`.

.. vale off

Create batch Dynamic Content items
**********************************

.. vale on

Creates multiple Dynamic Content items in a single request.

.. code-block:: php

   <?php

   $data = [
       [
           'name'    => 'Footer offer - Email',
           'content' => 'Get 10% off your next order.',
       ],
       [
           'name'    => 'Footer offer - SMS',
           'type'    => 'text',
           'content' => 'Reply YES for 10% off.',
       ],
   ];

   $dynamicContents = $dynamicContentApi->createBatch($data);

.. vale off

HTTP request
============

.. vale on

``POST /dynamiccontents/batch/new``

**Required permission:** ``dynamiccontent:dynamiccontents:create``

POST parameters
---------------

Pass an array of Dynamic Content objects. Each object accepts the same parameters as those described in :ref:`Create Dynamic Content <create Dynamic Content POST parameters>`. Mautic creates a new item for each object, even when the object includes an ``id``.

Response
========

* Returns ``201 Created`` when the request completes. The ``statusCodes`` array holds the result for each object, in the order of the request.
* Each status code is ``201`` for a created item, or ``400`` for an object with invalid parameters.

The response contains a ``dynamicContents`` array of Dynamic Content objects similar to :ref:`Get Dynamic Content <get Dynamic Content response>`, and a ``statusCodes`` array. When any object in the batch fails, the response also contains an ``errors`` object, keyed by the position of each failed object in the request.

Properties
----------

Refer to :ref:`Dynamic Content properties <get Dynamic Content properties>`.

.. vale off

.. _edit Dynamic Content:

Edit Dynamic Content
********************

.. vale on

Edits a Dynamic Content item.

This operation supports ``PUT`` or ``PATCH`` depending on the desired behavior:

* ``PUT``: **full replacement**. The request creates a new Dynamic Content item if the ID is missing. The new item gets the next available ID, not the ID in the URL. If the ID exists, the request clears all existing data and replaces it with the provided values. Fields you leave out of the request reset - for example, ``isPublished`` becomes ``false`` and ``category`` becomes ``null``.
* ``PATCH``: **partial update**. The request only updates field values based on the request data. The request fails when the Dynamic Content ID doesn't exist.

.. code-block:: php

   <?php

   $id   = 6;
   $data = [
       'name'    => 'Spring sale banner - final week',
       'content' => 'Last chance - save 20% until March 31.',
   ];

   // Send a PATCH request. Set to true to send a PUT request, which creates a new item if ID 6 isn't found
   $createIfNotFound = false;

   $dynamicContent = $dynamicContentApi->edit($id, $data, $createIfNotFound);

.. vale off

HTTP request
============

.. vale on

* ``PUT /dynamiccontents/ID/edit``: updates an existing Dynamic Content item or creates a new one when the ID doesn't exist.
* ``PATCH /dynamiccontents/ID/edit``: updates an existing Dynamic Content item. The request fails when the ID doesn't exist.

**Required permissions:** ``dynamiccontent:dynamiccontents:editown`` or ``dynamiccontent:dynamiccontents:editother``. When ``PUT`` creates a new item, the request requires ``dynamiccontent:dynamiccontents:create`` and ``dynamiccontent:dynamiccontents:editother``.

POST parameters
---------------

Accepts the same parameters as those described in :ref:`Create Dynamic Content <create Dynamic Content POST parameters>`. All parameters are optional for ``PATCH``.

A ``PUT`` request that updates an existing item must include:

* ``name``.
* ``type`` and ``language``. Without either one, the request fails with ``500 Internal Server Error``.
* ``isCampaignBased`` set to ``true``, or ``slotName`` and ``filters``. Without ``isCampaignBased``, Mautic treats the item as filter-based.

Response
========

* ``PUT``: returns ``200 OK`` when the request successfully updates the Dynamic Content item or ``201 Created`` when the request creates a Dynamic Content item.
* ``PATCH``: returns ``200 OK`` when the request successfully updates the Dynamic Content item or ``404 Not Found`` error when the Dynamic Content ID doesn't exist.

The response is a JSON object similar to :ref:`Get Dynamic Content <get Dynamic Content response>`.

Properties
----------

Refer to :ref:`Dynamic Content properties <get Dynamic Content properties>`.

.. vale off

Edit batch Dynamic Content items
********************************

.. vale on

Edits multiple Dynamic Content items in a single request. Like :ref:`Edit Dynamic Content <edit Dynamic Content>`, this operation supports ``PUT`` for full replacement or ``PATCH`` for a partial update. Unlike a single edit, a batch ``PUT`` doesn't create new items.

.. code-block:: php

   <?php

   $data = [
       [
           'id'      => 9,
           'content' => 'Get 15% off your next order.',
       ],
       [
           'id'   => 10,
           'type' => 'text',
       ],
   ];

   // Send a PATCH request. Set to true to send a PUT request
   $createIfNotFound = false;

   $dynamicContents = $dynamicContentApi->editBatch($data, $createIfNotFound);

.. vale off

HTTP request
============

.. vale on

* ``PUT /dynamiccontents/batch/edit``: replaces the data of existing Dynamic Content items.
* ``PATCH /dynamiccontents/batch/edit``: updates existing Dynamic Content items.

**Required permissions:** ``dynamiccontent:dynamiccontents:editown`` or ``dynamiccontent:dynamiccontents:editother``

POST parameters
---------------

Pass an array of Dynamic Content objects. Each object requires the ``id`` of an existing Dynamic Content item. It accepts the same parameters as those described in :ref:`Edit Dynamic Content <edit Dynamic Content>`, including the requirements for ``PUT``.

When an ``id`` doesn't exist, the request fails with ``500 Internal Server Error`` and Mautic doesn't change any item.

Response
========

* Returns ``200 OK`` when the request completes. The ``statusCodes`` array holds the result for each object, in the order of the request.
* Each status code is ``200`` for an updated item, or ``400`` for an object with invalid parameters.

The response contains a ``dynamicContents`` array of Dynamic Content objects similar to :ref:`Get Dynamic Content <get Dynamic Content response>`, and a ``statusCodes`` array. When any object in the batch fails, the response also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Dynamic Content properties <get Dynamic Content properties>`.

.. vale off

Delete Dynamic Content
**********************

.. vale on

Deletes a Dynamic Content item.

.. code-block:: php

   <?php

   $dynamicContent = $dynamicContentApi->delete($id);

.. vale off

HTTP request
============

.. vale on

``DELETE /dynamiccontents/ID/delete``

**Required permissions:** ``dynamiccontent:dynamiccontents:deleteown`` or ``dynamiccontent:dynamiccontents:deleteother``

Response
========

* Returns ``200 OK`` when the request successfully deletes the Dynamic Content item.
* Returns ``404 Not Found`` when the Dynamic Content ID doesn't exist.

The response is a JSON object containing the data of the deleted Dynamic Content item, similar to :ref:`Get Dynamic Content <get Dynamic Content response>`. The ``id`` in the response is ``null`` because the item no longer exists.

Properties
----------

Refer to :ref:`Dynamic Content properties <get Dynamic Content properties>`.

.. vale off

Delete batch Dynamic Content items
**********************************

.. vale on

Deletes multiple Dynamic Content items in a single request.

.. code-block:: php

   <?php

   $ids             = [9, 10];
   $dynamicContents = $dynamicContentApi->deleteBatch($ids);

.. vale off

HTTP request
============

.. vale on

``DELETE /dynamiccontents/batch/delete?ids=9,10``

**Required permissions:** ``dynamiccontent:dynamiccontents:deleteown`` or ``dynamiccontent:dynamiccontents:deleteother``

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

       Comma-separated list of the IDs of the Dynamic Content items to delete

When an ID doesn't exist, the request fails with ``500 Internal Server Error`` and Mautic doesn't delete any item.

Response
========

* Returns ``200 OK`` when the request completes.

The response contains a ``dynamicContents`` array with the data of the deleted Dynamic Content items, similar to :ref:`Get Dynamic Content <get Dynamic Content response>`. When the request can't delete an item, such as when the User lacks permission, the response also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Dynamic Content properties <get Dynamic Content properties>`.
