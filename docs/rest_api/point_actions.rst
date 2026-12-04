.. vale off

Point Actions
#############

.. vale on

Use this endpoint to manipulate and obtain details on Mautic's Point Actions. A Point Action changes a Contact's Points when the Contact does something, such as opening an Email or submitting a Form.

.. vale off

Permissions
***********

.. vale on

The Point Actions API uses the ``point:points`` permission set. Each endpoint requires the permission listed in its section. These permissions apply to every Point Action, whichever User created it.

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - Permission
     - Description
   * - ``point:points:view``
     - View Point Actions and the available Point Action types
   * - ``point:points:create``
     - Create new Point Actions
   * - ``point:points:edit``
     - Edit Point Actions
   * - ``point:points:delete``
     - Delete Point Actions
   * - ``point:points:publish``
     - Set ``isPublished``, ``publishUp``, and ``publishDown`` in create and edit requests
   * - ``point:points:full``
     - Full access to all Point Action operations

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
   $pointApi = $api->newApi("points", $auth, $apiUrl);

.. vale off

Get Point Action
****************

.. vale on

Retrieves an individual Point Action.

.. code-block:: php

   <?php

   //...
   $point = $pointApi->get($id);

.. vale off

HTTP request
============

.. vale on

``GET /points/ID``

**Required permission:** ``point:points:view``

.. _get Point Action response:

Response
========

* Returns ``200 OK`` when the request successfully retrieves the Point Action.

.. code-block:: json

   {
       "point": {
           "isPublished": true,
           "dateAdded": "2026-11-18T09:12:45+00:00",
           "dateModified": "2026-11-18T09:12:45+00:00",
           "createdBy": 1,
           "createdByUser": "Admin Mautic",
           "modifiedBy": 1,
           "modifiedByUser": "Admin Mautic",
           "id": 4,
           "name": "Opens the welcome Email",
           "category": {
               "createdByUser": "Admin Mautic",
               "modifiedByUser": "Admin Mautic",
               "id": 2,
               "title": "Onboarding",
               "alias": "onboarding",
               "description": null,
               "color": "4e5d9d",
               "bundle": "point"
           },
           "type": "email.open",
           "description": null,
           "publishUp": null,
           "publishDown": null,
           "delta": 10,
           "properties": {
               "emails": [
                   3
               ]
           },
           "repeatable": false,
           "projects": []
       }
   }

.. _get Point Action properties:

.. vale off

Point Action properties
-----------------------

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``isPublished``
     - boolean
     - Point Action activation status
   * - ``dateAdded``
     - datetime
     - Point Action record creation date and time
   * - ``dateModified``
     - datetime/null
     - Point Action record last modification date and time
   * - ``createdBy``
     - integer/null
     - ID of the User who created the Point Action
   * - ``createdByUser``
     - string/null
     - Name of the User who created the Point Action
   * - ``modifiedBy``
     - integer/null
     - ID of the User who last modified the Point Action
   * - ``modifiedByUser``
     - string/null
     - Name of the User who last modified the Point Action
   * - ``id``
     - integer
     - ID of the Point Action
   * - ``name``
     - string
     - Name of the Point Action
   * - ``category``
     - object/null
     - Category assigned to the Point Action, with its ``id``, ``title``, ``alias``, ``description``, ``color``, ``bundle``, ``createdByUser``, and ``modifiedByUser``. ``null`` when the Point Action has no Category
   * - ``type``
     - string
     - Point Action type. Refer to :ref:`Get Point Action types <get Point Action types>` for the available types
   * - ``description``
     - string/null
     - Description of the Point Action. ``null`` when the Point Action has no description
   * - ``publishUp``
     - datetime/null
     - Activation date and time for the Point Action
   * - ``publishDown``
     - datetime/null
     - Deactivation date and time for the Point Action
   * - ``delta``
     - integer
     - Number of Points that the Point Action adds to the Contact. A negative number subtracts Points
   * - ``properties``
     - object/array
     - Settings for the Point Action type, such as the Emails that an ``email.open`` Point Action applies to. Refer to :ref:`Point Action type properties <point action type properties>`. An empty array ``[]`` when the Point Action has no settings
   * - ``repeatable``
     - boolean
     - ``true`` when the Point Action changes the Contact's Points each time the Contact does the action. ``false`` when it changes them only the first time
   * - ``projects``
     - array
     - Projects the Point Action belongs to. Each item contains the Project's ``id`` and ``name``

.. vale on

The response doesn't include the Point Group that you can set with the ``group`` parameter.

.. _point action type properties:

.. vale off

Point Action type properties
----------------------------

.. vale on

The keys in ``properties`` depend on the Point Action ``type``:

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Type
     - Key
     - Description
   * - ``asset.download``
     - ``assets``
     - Array of Asset IDs. The Point Action applies to any Asset when the array is empty
   * - ``email.open``, ``email.send``
     - ``emails``
     - Array of Email IDs. The Point Action applies to any Email when the array is empty
   * - ``form.submit``
     - ``forms``
     - Array of Form IDs. The Point Action applies to any Form when the array is empty
   * - ``page.hit``
     - ``pages``
     - Array of Landing Page IDs. The Point Action applies to any Landing Page when the array is empty
   * - ``url.hit``
     - ``page_url``
     - URL to match. Plain text matches anywhere in the URL that the Contact visits
   * - ``url.hit``
     - ``page_hits``
     - Number of times the Contact visits the URL
   * - ``url.hit``
     - ``accumulative_time``, ``returns_within``, ``returns_after``
     - Total time the Contact spends on the site, and the time within or after which the Contact returns to the URL. Each value pairs with a ``_unit`` key, such as ``returns_within_unit``, that holds ``i`` for minutes, ``H`` for hours, ``d`` for days, or ``m`` for months. Mautic stores the time in seconds

Plugins can add more Point Action types with their own keys. Refer to :ref:`plugin_extensions/points:Point Actions`.

.. vale off

List Point Actions
******************

.. vale on

Retrieves a list of Point Actions.

.. code-block:: php

   <?php

   //...
   $points = $pointApi->getList($searchFilter, $start, $limit, $orderBy, $orderByDir, $publishedOnly, $minimal);

.. vale off

HTTP request
============

.. vale on

``GET /points``

**Required permission:** ``point:points:view``

Query parameters
----------------

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``search``
     - string
     - String or search command to filter Point Actions, such as ``is:published`` or ``category:onboarding``
   * - ``start``
     - integer
     - Starting row for the returned Point Actions - defaults to 0
   * - ``limit``
     - integer
     - Maximum number of Point Actions to return - defaults to the list limit set in Mautic's Configuration
   * - ``orderBy``
     - string
     - Property to sort by, such as ``name`` or ``dateAdded``
   * - ``orderByDir``
     - string
     - Order direction - ``asc`` or ``desc``
   * - ``published``
     - boolean
     - Returns only currently activated entities
   * - ``minimal``
     - boolean
     - Returns each Point Action without ``publishUp``, ``publishDown``, ``delta``, ``properties``, ``repeatable``, and ``projects``

Response
========

* Returns ``200 OK`` when the request successfully retrieves the Point Actions list.

.. code-block:: json

   {
       "total": 2,
       "points": [
           {
               "isPublished": true,
               "dateAdded": "2026-11-18T09:12:45+00:00",
               "dateModified": "2026-11-18T09:12:45+00:00",
               "createdBy": 1,
               "createdByUser": "Admin Mautic",
               "modifiedBy": 1,
               "modifiedByUser": "Admin Mautic",
               "id": 4,
               "name": "Opens the welcome Email",
               "category": {
                   "createdByUser": "Admin Mautic",
                   "modifiedByUser": "Admin Mautic",
                   "id": 2,
                   "title": "Onboarding",
                   "alias": "onboarding",
                   "description": null,
                   "color": "4e5d9d",
                   "bundle": "point"
               },
               "type": "email.open",
               "description": null,
               "publishUp": null,
               "publishDown": null,
               "delta": 10,
               "properties": {
                   "emails": [
                       3
                   ]
               },
               "repeatable": false,
               "projects": []
           },
           {
               "isPublished": true,
               "dateAdded": "2026-11-18T09:20:03+00:00",
               "dateModified": "2026-11-18T09:20:03+00:00",
               "createdBy": 1,
               "createdByUser": "Admin Mautic",
               "modifiedBy": 1,
               "modifiedByUser": "Admin Mautic",
               "id": 5,
               "name": "Downloads any Asset",
               "category": null,
               "type": "asset.download",
               "description": "Rewards every Asset download",
               "publishUp": null,
               "publishDown": null,
               "delta": 5,
               "properties": {
                   "assets": []
               },
               "repeatable": true,
               "projects": []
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
     - Total count of Point Actions
   * - ``points``
     - array
     - List of Point Actions

For the other properties, refer to :ref:`Point Action properties <get Point Action properties>`.

.. vale off

Create Point Action
*******************

.. vale on

Creates a new Point Action.

.. code-block:: php

   <?php

   $data = [
       'name'        => 'Opens the welcome Email',    // Required
       'type'        => 'email.open',                 // Required
       'delta'       => 10,
       'description' => 'Rewards Contacts who open the welcome Email',
       'category'    => 2,
       'repeatable'  => false,
   ];

   $point = $pointApi->create($data);

.. vale off

HTTP request
============

.. vale on

``POST /points/new``

**Required permission:** ``point:points:create``. To set ``isPublished``, ``publishUp``, or ``publishDown``, the request also requires ``point:points:publish``.

.. _create Point Action POST parameters:

POST parameters
---------------

.. vale off

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``name``
     - string
     - **Required.**

       Name of the Point Action
   * - ``type``
     - string
     - **Required.**

       Point Action type. Refer to :ref:`Get Point Action types <get Point Action types>` for the available types
   * - ``delta``
     - integer
     - Number of Points that the Point Action adds to the Contact. Use a negative number to subtract Points. Accepts values from -2147483648 to 2147483647. Defaults to ``0``
   * - ``description``
     - string
     - Description of the Point Action
   * - ``category``
     - integer
     - ID of the Category to assign to the Point Action
   * - ``group``
     - integer
     - ID of the Point Group whose score the Point Action changes, instead of the Contact's Points
   * - ``repeatable``
     - boolean
     - Set to ``true`` to change the Contact's Points each time the Contact does the action. Defaults to ``false``, which changes them only the first time
   * - ``isPublished``
     - boolean
     - Point Action activation status. Defaults to ``true``
   * - ``publishUp``
     - datetime
     - Activation date and time for the Point Action
   * - ``publishDown``
     - datetime
     - Deactivation date and time for the Point Action
   * - ``projects``
     - array
     - IDs of the Projects to assign the Point Action to

.. vale on

.. note::

   Mautic doesn't save ``properties`` when it creates a Point Action. To set ``properties``, create the Point Action, then send them in an :ref:`Edit Point Action <edit Point Action>` request.

When the User lacks ``point:points:publish``, Mautic creates the Point Action deactivated and ignores ``publishUp`` and ``publishDown``.

Response
========

* Returns ``201 Created`` when the request successfully creates a Point Action.
* Returns ``400 Bad Request`` when the request fails validation, such as when ``name`` is missing or ``type`` isn't an available Point Action type.

The response is a JSON object similar to :ref:`Get Point Action <get Point Action response>`.

Properties
----------

Refer to :ref:`Point Action properties <get Point Action properties>`.

.. vale off

Create batch Point Actions
**************************

.. vale on

Creates multiple Point Actions in a single request.

.. code-block:: php

   <?php

   $data = [
       [
           'name'  => 'Opens the welcome Email',
           'type'  => 'email.open',
           'delta' => 10,
       ],
       [
           'name'  => 'Submits the demo request Form',
           'type'  => 'form.submit',
           'delta' => 25,
       ],
   ];

   $points = $pointApi->createBatch($data);

.. vale off

HTTP request
============

.. vale on

``POST /points/batch/new``

**Required permission:** ``point:points:create``. To set ``isPublished``, ``publishUp``, or ``publishDown``, the request also requires ``point:points:publish``.

POST parameters
---------------

Pass an array of Point Action objects. Each Point Action object accepts the same parameters as those described in :ref:`Create Point Action <create Point Action POST parameters>`. The request creates a new Point Action for every object, even when the object includes an ``id``.

Response
========

* Returns ``201 Created`` when the request completes. The ``statusCodes`` array holds the result for each Point Action, in the order of the request.
* Each status code is ``201`` for a created Point Action, or ``400`` for a Point Action that fails validation.

The response contains a ``points`` array of Point Action objects similar to :ref:`Get Point Action <get Point Action response>` and a ``statusCodes`` array. When any Point Action in the batch fails, the response also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Point Action properties <get Point Action properties>`.

.. vale off

.. _edit Point Action:

Edit Point Action
*****************

.. vale on

Edits a Point Action.

This operation supports ``PUT`` or ``PATCH`` depending on the desired behavior:

* ``PUT``: **full replacement**. The request creates a new Point Action if the ID is missing. The new Point Action gets the next available ID, not the ID in the URL. If the ID exists, the request clears all existing data and replaces it with the provided values. Fields you leave out of the request reset - for example, ``description`` becomes ``null``.
* ``PATCH``: **partial update**. The request only updates field values based on the request data. The request fails when the Point Action ID doesn't exist.

.. code-block:: php

   <?php

   $id   = 4;
   $data = [
       'name'       => 'Opens a welcome Email',
       'delta'      => 15,
       'properties' => [
           'emails' => [3, 7],
       ],
   ];

   // Set to true to send PUT, which creates a new Point Action if ID 4 isn't found
   $createIfNotFound = false;

   $point = $pointApi->edit($id, $data, $createIfNotFound);

.. vale off

HTTP request
============

.. vale on

* ``PUT /points/ID/edit``: updates an existing Point Action or creates a new one when the ID doesn't exist.
* ``PATCH /points/ID/edit``: updates an existing Point Action. The request fails when the ID doesn't exist.

**Required permission:** ``point:points:edit``. When ``PUT`` creates a new Point Action, the request also requires ``point:points:create``. To set ``isPublished``, ``publishUp``, or ``publishDown``, the request also requires ``point:points:publish``.

POST parameters
---------------

Accepts the same parameters as those described in :ref:`Create Point Action <create Point Action POST parameters>`, plus ``properties``. All parameters are optional for ``PATCH``. A ``PUT`` request that updates an existing Point Action must include ``name`` and ``type``, otherwise it fails with ``400 Bad Request``. It must also include ``repeatable``, otherwise it fails with ``500 Internal Server Error``. When the request leaves out ``delta``, ``delta`` resets to ``0``.

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``properties``
     - object
     - Settings for the Point Action type. Refer to :ref:`Point Action type properties <point action type properties>` for the keys

Mautic reads ``properties`` with the keys of the type that the Point Action has before the request. A request that sends the keys of another type fails with ``400 Bad Request``. To change both the ``type`` and its ``properties``, send the new ``type`` in one request and the new ``properties`` in a second request.

When the User lacks ``point:points:publish``, Mautic ignores ``isPublished``, ``publishUp``, and ``publishDown``.

Response
========

* ``PUT``: returns ``200 OK`` when the request successfully updates the Point Action or ``201 Created`` when the request creates a Point Action.
* ``PATCH``: returns ``200 OK`` when the request successfully updates the Point Action or ``404 Not Found`` error when the Point Action ID doesn't exist.

The response is a JSON object similar to :ref:`Get Point Action <get Point Action response>`.

Properties
----------

Refer to :ref:`Point Action properties <get Point Action properties>`.

.. vale off

Edit batch Point Actions
************************

.. vale on

Edits multiple Point Actions in a single request. Like :ref:`Edit Point Action <edit Point Action>`, this operation supports ``PUT`` or ``PATCH``.

.. code-block:: php

   <?php

   $data = [
       [
           'id'    => 4,
           'delta' => 20,
       ],
       [
           'id'          => 5,
           'description' => 'Rewards downloads of the pricing sheet',
           'properties'  => [
               'assets' => [2],
           ],
       ],
   ];

   // Set to true to create new Point Actions for IDs that aren't found
   $createIfNotFound = false;

   $points = $pointApi->editBatch($data, $createIfNotFound);

.. vale off

HTTP request
============

.. vale on

* ``PUT /points/batch/edit``: updates existing Point Actions or creates new ones when an ID doesn't exist.
* ``PATCH /points/batch/edit``: updates existing Point Actions. The request fails for each ID that doesn't exist.

**Required permission:** ``point:points:edit``. When ``PUT`` creates a new Point Action, the request also requires ``point:points:create``. To set ``isPublished``, ``publishUp``, or ``publishDown``, the request also requires ``point:points:publish``.

POST parameters
---------------

Pass an array of Point Action objects. Each Point Action object requires an ``id`` and accepts the same parameters as those described in :ref:`Edit Point Action <edit Point Action>`, including the requirements for ``PUT``.

Response
========

* Returns ``200 OK`` when the request completes. The ``statusCodes`` array holds the result for each Point Action, in the order of the request.
* Each status code is ``200`` for an updated Point Action, ``201`` for a Point Action that ``PUT`` created, or ``404`` for an ID that ``PATCH`` didn't find.
* Returns ``500 Internal Server Error`` when the request mixes IDs that exist with IDs that don't. Mautic doesn't change any Point Action.

The response contains a ``points`` array of Point Action objects similar to :ref:`Get Point Action <get Point Action response>` and a ``statusCodes`` array. When any Point Action in the batch fails, the response also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Point Action properties <get Point Action properties>`.

.. vale off

Delete Point Action
*******************

.. vale on

Deletes a Point Action.

.. code-block:: php

   <?php

   $point = $pointApi->delete($id);

.. vale off

HTTP request
============

.. vale on

``DELETE /points/ID/delete``

**Required permission:** ``point:points:delete``

Response
========

* Returns ``200 OK`` when the request successfully deletes the Point Action.

The response is a JSON object containing the data of the deleted Point Action, similar to :ref:`Get Point Action <get Point Action response>`. The ``id`` in the response is ``null`` because the Point Action no longer exists.

Properties
----------

Refer to :ref:`Point Action properties <get Point Action properties>`.

.. vale off

Delete batch Point Actions
**************************

.. vale on

Deletes multiple Point Actions in a single request.

.. code-block:: php

   <?php

   $ids    = [4, 5];
   $points = $pointApi->deleteBatch($ids);

.. vale off

HTTP request
============

.. vale on

``DELETE /points/batch/delete?ids=4,5``

**Required permission:** ``point:points:delete``

Query parameters
----------------

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``ids``
     - string
     - **Required.**

       Comma-separated list of the IDs of the Point Actions to delete

Response
========

* Returns ``200 OK`` when the request completes.
* Returns ``500 Internal Server Error`` when the request mixes IDs that exist with IDs that don't. Mautic doesn't delete any Point Action.

The response contains a ``points`` array with the data of the deleted Point Actions, similar to :ref:`Get Point Action <get Point Action response>`. When the request can't delete a Point Action, the response also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Point Action properties <get Point Action properties>`.

.. _get Point Action types:

.. vale off

Get Point Action types
**********************

.. vale on

Retrieves an array of available Point Action types.

.. code-block:: php

   <?php

   //...
   $pointActionTypes = $pointApi->getPointActionTypes();

.. vale off

HTTP request
============

.. vale on

``GET /points/actions/types``

**Required permission:** ``point:points:view``

Response
========

* Returns ``200 OK`` when the request successfully retrieves the Point Action types.

.. code-block:: json

   {
       "pointActionTypes": {
           "asset.download": "Downloads an asset",
           "email.send": "Is sent an email",
           "email.open": "Opens an email",
           "form.submit": "Submits a form",
           "page.hit": "Visits a landing page",
           "url.hit": "Visits specific URL"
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
   * - ``pointActionTypes``
     - object
     - Available Point Action types. Each key is a value you can use for ``type``, and each value is the type's label. The list also includes types that Plugins add
