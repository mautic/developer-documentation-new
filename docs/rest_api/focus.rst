Focus
#####

Use this endpoint to manipulate and obtain details on Mautic's Focus Items.

.. vale off

.. _focus permissions:

Permissions
***********

.. vale on

The Focus API uses the ``focus:items`` permission set. Each endpoint requires the permission listed in its section. Mautic evaluates the ``own`` and ``other`` permissions against the User who created the Focus Item, as stored in its ``createdBy`` property.

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - Permission
     - Description
   * - ``focus:items:viewown``
     - View Focus Items created by the authenticated User
   * - ``focus:items:viewother``
     - View Focus Items created by other Users
   * - ``focus:items:editown``
     - Edit Focus Items created by the authenticated User
   * - ``focus:items:editother``
     - Edit Focus Items created by other Users
   * - ``focus:items:create``
     - Create new Focus Items
   * - ``focus:items:deleteown``
     - Delete Focus Items created by the authenticated User
   * - ``focus:items:deleteother``
     - Delete Focus Items created by other Users
   * - ``focus:items:publishown``
     - Set the publication status and dates of Focus Items created by the authenticated User
   * - ``focus:items:publishother``
     - Set the publication status and dates of Focus Items created by other Users
   * - ``focus:items:full``
     - Full access to all Focus Item operations

To set ``isPublished``, ``publishUp``, or ``publishDown`` in a create or edit request, the User also needs ``focus:items:publishown`` or ``focus:items:publishother``. Without that permission, a create request sets ``isPublished`` to ``false`` and ignores the dates, and an edit request leaves all three properties unchanged.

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
   $focusApi = $api->newApi("focus", $auth, $apiUrl);

.. vale off

Get Focus Item
**************

.. vale on

Retrieves an individual Focus Item.

.. code-block:: php

   <?php

   //...
   $focus = $focusApi->get($id);

.. vale off

HTTP request
============

.. vale on

``GET /focus/ID``

**Required permissions:** ``focus:items:viewown`` or ``focus:items:viewother``

.. _get Focus Item response:

Response
========

* Returns ``200 OK`` when the request successfully retrieves the Focus Item.
* Returns ``404 Not Found`` when the Focus Item ID doesn't exist.

.. code-block:: json

   {
       "focus": {
           "isPublished": true,
           "dateAdded": "2026-12-04T06:57:11+00:00",
           "dateModified": "2026-12-04T06:57:11+00:00",
           "createdBy": 1,
           "createdByUser": "Admin Mautic",
           "modifiedBy": 1,
           "modifiedByUser": "Admin Mautic",
           "id": 3,
           "name": "Newsletter sign-up bar",
           "category": {
               "createdByUser": "Admin Mautic",
               "modifiedByUser": "Admin Mautic",
               "id": 1,
               "title": "Blog",
               "alias": "blog",
               "description": null,
               "color": null,
               "bundle": "plugin:focus"
           },
           "description": "Asks blog visitors to subscribe",
           "type": "form",
           "website": "https://example.com",
           "style": "bar",
           "publishUp": null,
           "publishDown": null,
           "properties": {
               "bar": {
                   "allow_hide": 1,
                   "push_page": 1,
                   "sticky": 1,
                   "size": "large",
                   "placement": "top"
               },
               "modal": {
                   "placement": null
               },
               "notification": {
                   "placement": null
               },
               "page": [],
               "animate": 1,
               "link_activation": 1,
               "colors": {
                   "primary": "4e5d9d",
                   "text": "ffffff",
                   "button": "fdb933",
                   "button_text": "000000"
               },
               "content": {
                   "headline": "Get our newsletter",
                   "tagline": "One Email a month",
                   "link_text": null,
                   "link_url": null,
                   "link_new_window": null,
                   "font": "Arial, Helvetica, sans-serif",
                   "css": null
               },
               "when": "immediately",
               "timeout": null,
               "frequency": "everypage",
               "stop_after_conversion": 1,
               "stop_after_close": null
           },
           "utmTags": {
               "utmSource": null,
               "utmMedium": null,
               "utmCampaign": null,
               "utmContent": null
           },
           "form": 2,
           "htmlMode": "basic",
           "html": null,
           "editor": null,
           "cache": null,
           "projects": [
               {
                   "id": 1,
                   "name": "Spring campaign"
               }
           ]
       }
   }

.. _get Focus Item properties:

Focus Item properties
---------------------

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``isPublished``
     - boolean
     - Focus Item publication status
   * - ``dateAdded``
     - datetime/null
     - Focus Item record creation date and time
   * - ``dateModified``
     - datetime/null
     - Focus Item record last modification date and time
   * - ``createdBy``
     - integer/null
     - ID of the User who created the Focus Item
   * - ``createdByUser``
     - string/null
     - Name of the User who created the Focus Item
   * - ``modifiedBy``
     - integer/null
     - ID of the User who last modified the Focus Item
   * - ``modifiedByUser``
     - string/null
     - Name of the User who last modified the Focus Item
   * - ``id``
     - integer
     - ID of the Focus Item
   * - ``name``
     - string
     - Name of the Focus Item
   * - ``category``
     - object/null
     - Category of the Focus Item. ``null`` when the Focus Item has no Category
   * - ``description``
     - string/null
     - Description of the Focus Item. ``null`` when the Focus Item has no description
   * - ``type``
     - string
     - What the Focus Item does - ``form`` to collect data with a Form, ``notice`` to display a message, or ``link`` to direct visitors to a URL
   * - ``website``
     - string/null
     - URL of the website where the Focus Item displays. Mautic uses it for the builder preview
   * - ``style``
     - string
     - How the Focus Item displays - ``bar``, ``modal``, ``notification``, or ``page``
   * - ``publishUp``
     - datetime/null
     - Date and time when the Focus Item becomes available
   * - ``publishDown``
     - datetime/null
     - Date and time when the Focus Item stops being available
   * - ``properties``
     - object/null
     - Display, color, content, and engagement settings. Refer to :ref:`Focus Item display properties <focus item display properties>`
   * - ``utmTags``
     - object/null
     - UTM tags that Mautic adds to the tracked link of a ``link`` Focus Item - ``utmSource``, ``utmMedium``, ``utmCampaign``, and ``utmContent``
   * - ``form``
     - integer/null
     - ID of the Form that a ``form`` Focus Item displays
   * - ``htmlMode``
     - string/null
     - Content mode - ``basic`` to build the content from ``properties.content``, ``editor`` to use ``editor``, or ``html`` to use ``html``
   * - ``html``
     - string/null
     - Custom HTML content, used when ``htmlMode`` is ``html``
   * - ``editor``
     - string/null
     - Content from the WYSIWYG editor, used when ``htmlMode`` is ``editor``
   * - ``cache``
     - string/null
     - **Read-only.** Mautic doesn't populate this property, so its value is ``null``
   * - ``projects``
     - array
     - Projects that the Focus Item belongs to, each with its ``id`` and ``name``. Empty when the Focus Item belongs to no Project

.. _focus item display properties:

Focus Item display properties
-----------------------------

Responses return each yes-or-no setting in ``properties`` as ``1`` when it's on, and as ``0`` or ``null`` when it's off. Send these settings as booleans in a request. Mautic stores a setting that a create or ``PUT`` request leaves out as ``null``, not as the default that the Focus Item builder shows.

The ``properties`` object holds these keys:

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``bar``
     - object
     - Settings for the ``bar`` style - the yes-or-no settings ``allow_hide``, ``push_page``, and ``sticky``, ``size`` as ``large`` or ``regular``, and ``placement`` as ``top`` or ``bottom``
   * - ``modal``
     - object
     - Settings for the ``modal`` style - ``placement`` as ``top``, ``middle``, or ``bottom``
   * - ``notification``
     - object
     - Settings for the ``notification`` style - ``placement`` as ``top_left``, ``top_right``, ``bottom_left``, or ``bottom_right``
   * - ``page``
     - array
     - Settings for the ``page`` style. This style has no settings, so the value is an empty array
   * - ``animate``
     - integer/null
     - Yes-or-no setting. Whether the Focus Item animates when it displays
   * - ``link_activation``
     - integer/null
     - Yes-or-no setting. Whether clicking a link on the website also displays the Focus Item, when ``when`` is ``leave``
   * - ``colors``
     - object
     - Hexadecimal colors without the ``#`` - ``primary``, ``text``, ``button``, and ``button_text``
   * - ``content``
     - object
     - Content for the ``basic`` content mode - ``headline``, ``tagline``, ``link_text``, ``link_url``, the yes-or-no setting ``link_new_window``, ``font``, and custom ``css``
   * - ``when``
     - string
     - When the Focus Item displays - ``immediately``, ``scroll_slight``, ``scroll_middle``, ``scroll_bottom``, or ``leave``
   * - ``timeout``
     - string/null
     - Delay in seconds before the Focus Item displays
   * - ``frequency``
     - string
     - How often the Focus Item displays to a visitor - ``everypage``, ``once``, ``q2min``, ``q15min``, ``hourly``, or ``daily``
   * - ``stop_after_conversion``
     - integer/null
     - Yes-or-no setting. Whether the Focus Item stops displaying after the visitor converts
   * - ``stop_after_close``
     - integer/null
     - Yes-or-no setting. Whether the Focus Item stops displaying after the visitor closes it

.. vale off

List Focus Items
****************

.. vale on

Retrieves a list of Focus Items.

.. code-block:: php

   <?php

   //...
   $focusItems = $focusApi->getList($searchFilter, $start, $limit, $orderBy, $orderByDir, $publishedOnly, $minimal);

.. vale off

HTTP request
============

.. vale on

``GET /focus``

**Required permissions:** ``focus:items:viewown`` or ``focus:items:viewother``. With only ``focus:items:viewown``, the list contains only the Focus Items that the authenticated User created.

The API library's ``$publishedOnly`` argument sends a ``publishedOnly`` parameter, which this endpoint ignores. To filter by publication status with the library, add ``is:published`` to ``$searchFilter``.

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
     - String or search command to filter Focus Items, such as ``is:published``, ``is:mine``, ``category:{category_alias}``, or ``ids:3,4``
   * - ``start``
     - integer
     - Starting row for the returned Focus Items - defaults to ``0``
   * - ``limit``
     - integer
     - Maximum number of Focus Items to return - defaults to the list limit set in Mautic's Configuration
   * - ``orderBy``
     - string
     - Property to sort by, in ``camelCase``, such as ``name`` or ``dateAdded``
   * - ``orderByDir``
     - string
     - Order direction - ``asc`` or ``desc``
   * - ``published``
     - boolean
     - Returns only Focus Items whose ``isPublished`` value is ``true``
   * - ``minimal``
     - boolean
     - Returns only the ``id``, ``name``, ``category``, and publication properties of each Focus Item

Response
========

* Returns ``200 OK`` when the request successfully retrieves the Focus Items list.

.. code-block:: json

   {
       "total": 2,
       "focus": {
           "3": {
               "isPublished": true,
               "dateAdded": "2026-12-04T06:57:11+00:00",
               "dateModified": "2026-12-04T06:57:11+00:00",
               "createdBy": 1,
               "createdByUser": "Admin Mautic",
               "modifiedBy": 1,
               "modifiedByUser": "Admin Mautic",
               "id": 3,
               "name": "Newsletter sign-up bar",
               "category": {
                   "createdByUser": "Admin Mautic",
                   "modifiedByUser": "Admin Mautic",
                   "id": 1,
                   "title": "Blog",
                   "alias": "blog",
                   "description": null,
                   "color": null,
                   "bundle": "plugin:focus"
               },
               "description": "Asks blog visitors to subscribe",
               "type": "form",
               "website": "https://example.com",
               "style": "bar",
               "publishUp": null,
               "publishDown": null,
               "properties": {
                   "bar": {
                       "allow_hide": 1,
                       "push_page": 1,
                       "sticky": 1,
                       "size": "large",
                       "placement": "top"
                   },
                   "modal": {
                       "placement": null
                   },
                   "notification": {
                       "placement": null
                   },
                   "page": [],
                   "animate": 1,
                   "link_activation": 1,
                   "colors": {
                       "primary": "4e5d9d",
                       "text": "ffffff",
                       "button": "fdb933",
                       "button_text": "000000"
                   },
                   "content": {
                       "headline": "Get our newsletter",
                       "tagline": "One Email a month",
                       "link_text": null,
                       "link_url": null,
                       "link_new_window": null,
                       "font": "Arial, Helvetica, sans-serif",
                       "css": null
                   },
                   "when": "immediately",
                   "timeout": null,
                   "frequency": "everypage",
                   "stop_after_conversion": 1,
                   "stop_after_close": null
               },
               "utmTags": {
                   "utmSource": null,
                   "utmMedium": null,
                   "utmCampaign": null,
                   "utmContent": null
               },
               "form": 2,
               "htmlMode": "basic",
               "html": null,
               "editor": null,
               "cache": null,
               "projects": [
                   {
                       "id": 1,
                       "name": "Spring campaign"
                   }
               ]
           },
           "4": {
               "isPublished": false,
               "...": "..."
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
     - Total count of Focus Items that match the request
   * - ``focus``
     - object
     - Focus Items keyed by their ID

For the properties of each Focus Item, refer to :ref:`Focus Item properties <get Focus Item properties>`.

.. vale off

Create Focus Item
*****************

.. vale on

Creates a new Focus Item.

.. code-block:: php

   <?php

   $data = [
       'name'        => 'Newsletter sign-up bar', // Required
       'type'        => 'form',                   // Required
       'style'       => 'bar',                    // Required
       'description' => 'Asks blog visitors to subscribe',
       'website'     => 'https://example.com',
       'form'        => 2,
       'isPublished' => true,
       'html_mode'   => 'basic',
       'properties'  => [
           'bar' => [
               'size'      => 'large',
               'placement' => 'top',
           ],
           'colors' => [
               'primary' => '4e5d9d',
           ],
           'content' => [
               'headline' => 'Get our newsletter',
               'tagline'  => 'One Email a month',
           ],
           'when'      => 'immediately',
           'frequency' => 'everypage',
       ],
   ];

   $focus = $focusApi->create($data);

.. vale off

HTTP request
============

.. vale on

``POST /focus/new``

**Required permission:** ``focus:items:create``. Setting ``isPublished``, ``publishUp``, or ``publishDown`` also requires ``focus:items:publishown``, as described in :ref:`Permissions <focus permissions>`.

.. _create Focus Item POST parameters:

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

       Name of the Focus Item
   * - ``type``
     - string
     - **Required.**

       What the Focus Item does - ``form``, ``notice``, or ``link``
   * - ``style``
     - string
     - **Required.**

       How the Focus Item displays - ``bar``, ``modal``, ``notification``, or ``page``
   * - ``description``
     - string
     - Description of the Focus Item
   * - ``website``
     - string
     - URL of the website where the Focus Item displays
   * - ``form``
     - integer
     - ID of the Form to display. Applies when ``type`` is ``form``
   * - ``category``
     - integer
     - ID of a Category for Focus Items
   * - ``projects``
     - array
     - IDs of the Projects to assign the Focus Item to
   * - ``isPublished``
     - boolean
     - Publication status. Defaults to ``true``
   * - ``publishUp``
     - datetime
     - Date and time when the Focus Item becomes available
   * - ``publishDown``
     - datetime
     - Date and time when the Focus Item stops being available
   * - ``html_mode``
     - string
     - Content mode - ``basic``, ``editor``, or ``html``. Defaults to ``basic``. The response returns this value as ``htmlMode``
   * - ``editor``
     - string
     - Content for the ``editor`` content mode
   * - ``html``
     - string
     - Content for the ``html`` content mode
   * - ``properties``
     - object
     - Display, color, content, and engagement settings. Refer to :ref:`Focus Item display properties <focus item display properties>`
   * - ``utmTags``
     - object
     - UTM tags for the tracked link of a ``link`` Focus Item - ``utmSource``, ``utmMedium``, ``utmCampaign``, and ``utmContent``

Response
========

* Returns ``201 Created`` when the request successfully creates a Focus Item.
* Returns ``400 Bad Request`` when ``name``, ``type``, or ``style`` is missing. The ``errors`` array names each missing parameter.

The response is a JSON object similar to :ref:`Get Focus Item <get Focus Item response>`.

Properties
----------

Refer to :ref:`Focus Item properties <get Focus Item properties>`.

.. vale off

Create batch Focus Items
************************

.. vale on

Creates multiple Focus Items in a single request.

.. code-block:: php

   <?php

   $data = [
       [
           'name'  => 'Newsletter sign-up bar',
           'type'  => 'form',
           'style' => 'bar',
           'form'  => 2,
       ],
       [
           'name'  => 'Webinar announcement',
           'type'  => 'notice',
           'style' => 'modal',
       ],
   ];

   $focusItems = $focusApi->createBatch($data);

.. vale off

HTTP request
============

.. vale on

``POST /focus/batch/new``

**Required permission:** ``focus:items:create``

POST parameters
---------------

Pass an array of Focus Item objects. Each object accepts the same parameters as those described in :ref:`Create Focus Item <create Focus Item POST parameters>`. The request always creates new Focus Items. To update existing ones, use :ref:`Edit batch Focus Items <edit batch Focus Items>`.

Response
========

* Returns ``201 Created`` when the request completes. The ``statusCodes`` array holds the result for each Focus Item, in the order of the request.
* Each status code is ``201`` for a created Focus Item, or an error code such as ``400`` for a Focus Item that Mautic couldn't create.

The response contains a ``focus`` array of Focus Item objects similar to :ref:`Get Focus Item <get Focus Item response>`, and a ``statusCodes`` array. When any Focus Item in the batch fails, the response also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Focus Item properties <get Focus Item properties>`.

.. vale off

.. _edit Focus Item:

Edit Focus Item
***************

.. vale on

Edits a Focus Item.

This operation supports ``PUT`` or ``PATCH`` depending on the desired behavior:

* ``PUT``: **full replacement**. The request creates a new Focus Item if the ID is missing. The new Focus Item gets the next available ID, not the ID in the URL. If the ID exists, the request clears all existing data and replaces it with the provided values. Properties you leave out of the request reset - for example, ``description`` becomes ``null`` and ``isPublished`` becomes ``false``.
* ``PATCH``: **partial update**. The request only updates field values based on the request data. The request fails when the Focus Item ID doesn't exist.

.. code-block:: php

   <?php

   $id   = 3;
   $data = [
       'name'        => 'Newsletter sign-up modal',
       'type'        => 'form',
       'style'       => 'modal',
       'description' => 'Asks returning visitors to subscribe',
       'form'        => 2,
       'properties'  => [
           'modal' => [
               'placement' => 'middle',
           ],
           'when'      => 'scroll_middle',
           'frequency' => 'once',
       ],
   ];

   // Create a new Focus Item if ID 3 isn't found
   $createIfNotFound = true;

   $focus = $focusApi->edit($id, $data, $createIfNotFound);

.. vale off

HTTP request
============

.. vale on

* ``PUT /focus/ID/edit``: updates an existing Focus Item or creates a new one when the ID doesn't exist.
* ``PATCH /focus/ID/edit``: updates an existing Focus Item. The request fails when the ID doesn't exist.

**Required permissions:** ``focus:items:editown`` or ``focus:items:editother``. When ``PUT`` creates a new Focus Item, the request also requires ``focus:items:create``. Changing ``isPublished``, ``publishUp``, or ``publishDown`` also requires ``focus:items:publishown`` or ``focus:items:publishother``, as described in :ref:`Permissions <focus permissions>`.

POST parameters
---------------

Accepts the same parameters as those described in :ref:`Create Focus Item <create Focus Item POST parameters>`. All parameters are optional for ``PATCH``. A ``PUT`` request must include ``name``, ``type``, and ``style``.

Response
========

* ``PUT``: returns ``200 OK`` when the request successfully updates the Focus Item or ``201 Created`` when the request creates a Focus Item.
* ``PATCH``: returns ``200 OK`` when the request successfully updates the Focus Item or ``404 Not Found`` error when the Focus Item ID doesn't exist.

The response is a JSON object similar to :ref:`Get Focus Item <get Focus Item response>`.

Properties
----------

Refer to :ref:`Focus Item properties <get Focus Item properties>`.

.. vale off

.. _edit batch Focus Items:

Edit batch Focus Items
**********************

.. vale on

Edits multiple Focus Items in a single request. Like :ref:`Edit Focus Item <edit Focus Item>`, this operation supports ``PUT`` or ``PATCH``.

.. code-block:: php

   <?php

   $data = [
       [
           'id'          => 3,
           'description' => 'Asks returning visitors to subscribe',
       ],
       [
           'id'          => 4,
           'description' => 'Announces the spring webinar',
       ],
   ];

   // Set to true to create new Focus Items for IDs that aren't found
   $createIfNotFound = false;

   $focusItems = $focusApi->editBatch($data, $createIfNotFound);

.. vale off

HTTP request
============

.. vale on

* ``PUT /focus/batch/edit``: updates existing Focus Items or creates new ones when an ID doesn't exist.
* ``PATCH /focus/batch/edit``: updates existing Focus Items. The request fails for each ID that doesn't exist.

**Required permissions:** ``focus:items:editown`` or ``focus:items:editother``. When ``PUT`` creates a new Focus Item, the request also requires ``focus:items:create``.

POST parameters
---------------

Pass an array of Focus Item objects. Each object requires an ``id`` and accepts the same parameters as those described in :ref:`Edit Focus Item <edit Focus Item>`.

.. note::

   Don't mix the IDs of existing Focus Items with IDs that don't exist in one batch. A batch that mixes them fails with ``500 Internal Server Error`` and changes nothing.

Response
========

* Returns ``200 OK`` when the request completes. The ``statusCodes`` array holds the result for each Focus Item, in the order of the request.
* Each status code is ``200`` for an updated Focus Item, ``201`` for a Focus Item that ``PUT`` created, or ``404`` for an ID that ``PATCH`` didn't find.

The response contains a ``focus`` array of Focus Item objects similar to :ref:`Get Focus Item <get Focus Item response>`, and a ``statusCodes`` array. When any Focus Item in the batch fails, the response also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Focus Item properties <get Focus Item properties>`.

.. vale off

Delete Focus Item
*****************

.. vale on

Deletes a Focus Item.

.. code-block:: php

   <?php

   $focus = $focusApi->delete($id);

.. vale off

HTTP request
============

.. vale on

``DELETE /focus/ID/delete``

**Required permissions:** ``focus:items:deleteown`` or ``focus:items:deleteother``

Response
========

* Returns ``200 OK`` when the request successfully deletes the Focus Item.
* Returns ``404 Not Found`` when the Focus Item ID doesn't exist.

The response is a JSON object containing the data of the deleted Focus Item, similar to :ref:`Get Focus Item <get Focus Item response>`. The ``id`` in the response is ``null`` because the Focus Item no longer exists.

Properties
----------

Refer to :ref:`Focus Item properties <get Focus Item properties>`.

.. vale off

Delete batch Focus Items
************************

.. vale on

Deletes multiple Focus Items in a single request.

.. code-block:: php

   <?php

   $ids        = [3, 4];
   $focusItems = $focusApi->deleteBatch($ids);

.. vale off

HTTP request
============

.. vale on

``DELETE /focus/batch/delete?ids=3,4``

**Required permissions:** ``focus:items:deleteown`` or ``focus:items:deleteother``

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

       Comma-separated list of the IDs of the Focus Items to delete

.. note::

   Don't mix the IDs of existing Focus Items with IDs that don't exist in one request. A request that mixes them fails with ``500 Internal Server Error`` and deletes nothing.

Response
========

* Returns ``200 OK`` when the request completes.

The response contains a ``focus`` array with the data of the deleted Focus Items, similar to :ref:`Get Focus Item <get Focus Item response>`. The array is empty when none of the IDs exist. When the request can't delete a Focus Item, such as when the User lacks the permission, the response also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Focus Item properties <get Focus Item properties>`.

.. vale off

Generate Focus Item JavaScript
******************************

.. vale on

Generates the JavaScript that displays a Focus Item on a website. The script contains the Focus Item's content, styles, and display settings. Mautic generates the script for any Focus Item, whatever its ``isPublished`` value. The Mautic API library has no method for this endpoint.

.. vale off

HTTP request
============

.. vale on

``POST /focus/ID/js``

**Required permission:** none. The endpoint doesn't require a ``focus:items`` permission, so any authenticated API User can call it.

Response
========

* Returns ``200 OK`` when the request successfully generates the JavaScript.
* Returns ``500 Internal Server Error`` when the Focus Item ID doesn't exist.

.. code-block:: json

   {
       "js": "(function(window){if(typeof window.MauticFocusParentHeadStyleInserted=='undefined'){window.MauticFocusParentHeadStyleInserted=!1}\nwindow.MauticFocus3=function(){...}"
   }

Properties
----------

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``js``
     - string
     - Minified JavaScript that displays the Focus Item
