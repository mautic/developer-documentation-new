Marketing Messages
##################

Use this endpoint to obtain details on, create, edit, or delete Mautic's Marketing Messages. A Marketing Message groups one message for each Channel, such as an Email and a Text Message, under a single name.

.. vale off

.. _Marketing Message permissions:

Permissions
***********

.. vale on

The Marketing Messages API uses the ``channel:messages`` permission set. Each endpoint requires the permission listed in its section.

For the ``own`` and ``other`` permission levels, Mautic compares the authenticated User with the User who created the Marketing Message - the ``createdBy`` field.

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - Permission
     - Description
   * - ``channel:messages:viewown``
     - View Marketing Messages created by the authenticated User
   * - ``channel:messages:viewother``
     - View Marketing Messages created by other Users
   * - ``channel:messages:editown``
     - Edit Marketing Messages created by the authenticated User
   * - ``channel:messages:editother``
     - Edit Marketing Messages created by other Users
   * - ``channel:messages:create``
     - Create new Marketing Messages
   * - ``channel:messages:deleteown``
     - Delete Marketing Messages created by the authenticated User
   * - ``channel:messages:deleteother``
     - Delete Marketing Messages created by other Users
   * - ``channel:messages:publishown``
     - Change the ``isPublished``, ``publishUp``, and ``publishDown`` values of Marketing Messages created by the authenticated User
   * - ``channel:messages:publishother``
     - Change the ``isPublished``, ``publishUp``, and ``publishDown`` values of Marketing Messages created by other Users
   * - ``channel:messages:full``
     - Full access to all Marketing Message operations

Without ``channel:messages:publishown`` or ``channel:messages:publishother``, a create request saves the Marketing Message with ``isPublished`` set to ``false`` and ignores ``publishUp`` and ``publishDown``. An edit request ignores all three values.

.. vale off

.. _Marketing Message Channels:

Channels
********

.. vale on

The ``channels`` property holds one entry for each Channel type of the Marketing Message. The Channel types available depend on your Mautic configuration:

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - Channel type
     - Availability
   * - ``email``
     - Always available. The ``channelId`` is the ID of an Email.
   * - ``sms``
     - Available when Mautic has an enabled SMS transport. The ``channelId`` is the ID of a Text Message.
   * - ``notification``
     - Available when you turn on the OneSignal Plugin. The ``channelId`` is the ID of a web Notification.
   * - ``mobile_notification``
     - Available when you turn on the OneSignal Plugin and it supports mobile Notifications. The ``channelId`` is the ID of a mobile Notification.
   * - ``tweet``
     - Available when you turn on the Twitter Plugin. The ``channelId`` is the ID of a Tweet.

Requests and responses use different shapes for ``channels``:

* In a request, ``channels`` is an object keyed by Channel type, such as ``{"email": {"channelId": 12, "isEnabled": true}}``. Include only Channel types that your Mautic instance makes available. A request with any other Channel type fails with ``400 Bad Request``.
* In a response, ``channels`` is a list of Channel objects. Each object has a ``channel`` property that holds the Channel type.

In create and ``PUT`` requests, and in ``PATCH`` requests that include ``channels``, Mautic turns off each available Channel type that the request leaves out. A ``PATCH`` request without ``channels`` leaves the Channels unchanged.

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
   $initAuth   = new ApiAuth();
   $auth       = $initAuth->newAuth($settings);
   $apiUrl     = "https://example.com";
   $api        = new MauticApi();
   $messageApi = $api->newApi("messages", $auth, $apiUrl);

.. vale off

Get Marketing Message
*********************

.. vale on

Retrieves an individual Marketing Message.

.. code-block:: php

   <?php

   //...
   $message = $messageApi->get($id);

.. vale off

HTTP request
============

.. vale on

``GET /messages/ID``

**Required permissions:** ``channel:messages:viewown`` or ``channel:messages:viewother``

.. _get Marketing Message response:

Response
========

* Returns ``200 OK`` when the request successfully retrieves the Marketing Message.
* Returns ``404 Not Found`` when no Marketing Message has the ID.

.. code-block:: json

   {
       "message": {
           "isPublished": true,
           "dateAdded": "2026-11-18T09:12:45+00:00",
           "dateModified": "2026-11-18T09:12:45+00:00",
           "createdBy": 1,
           "createdByUser": "Admin Mautic",
           "modifiedBy": 1,
           "modifiedByUser": "Admin Mautic",
           "id": 4,
           "name": "Spring sale",
           "description": "Announces the spring sale on each Contact's preferred Channel",
           "publishUp": null,
           "publishDown": null,
           "channels": [
               {
                   "id": 7,
                   "channel": "email",
                   "channelId": 12,
                   "channelName": "Spring sale announcement",
                   "isEnabled": true
               },
               {
                   "id": 8,
                   "channel": "sms",
                   "channelId": 3,
                   "channelName": "Spring sale text",
                   "isEnabled": true
               }
           ],
           "category": {
               "createdByUser": "Admin Mautic",
               "modifiedByUser": "Admin Mautic",
               "id": 5,
               "title": "Seasonal campaigns",
               "alias": "seasonal-campaigns",
               "description": null,
               "color": null,
               "bundle": "messages"
           },
           "projects": []
       }
   }

.. _get Marketing Message properties:

.. vale off

Marketing Message properties
----------------------------

.. vale on

.. vale off

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``isPublished``
     - boolean
     - Marketing Message publication status
   * - ``dateAdded``
     - datetime
     - Marketing Message creation date and time
   * - ``dateModified``
     - datetime/null
     - Marketing Message last modification date and time
   * - ``createdBy``
     - integer/null
     - ID of the User who created the Marketing Message
   * - ``createdByUser``
     - string/null
     - Name of the User who created the Marketing Message
   * - ``modifiedBy``
     - integer/null
     - ID of the User who last modified the Marketing Message
   * - ``modifiedByUser``
     - string/null
     - Name of the User who last modified the Marketing Message
   * - ``id``
     - integer
     - ID of the Marketing Message
   * - ``name``
     - string
     - Name of the Marketing Message
   * - ``description``
     - string/null
     - Description of the Marketing Message. ``null`` when the Marketing Message has no description
   * - ``publishUp``
     - datetime/null
     - Date and time when the Marketing Message becomes available
   * - ``publishDown``
     - datetime/null
     - Date and time when the Marketing Message stops being available
   * - ``channels``
     - array
     - List of the Marketing Message's Channels. Refer to :ref:`Channel properties <get Marketing Message Channel properties>`
   * - ``category``
     - object/null
     - Category assigned to the Marketing Message, with its ``id``, ``title``, ``alias``, ``description``, ``color``, ``bundle``, ``createdByUser``, and ``modifiedByUser``. ``null`` when the Marketing Message has no Category
   * - ``projects``
     - array
     - Projects assigned to the Marketing Message. Each entry has the Project's ``id`` and ``name``

.. vale on

.. _get Marketing Message Channel properties:

Channel properties
------------------

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``id``
     - integer
     - **Read-only.** ID of the Channel record of the Marketing Message
   * - ``channel``
     - string
     - Channel type, such as ``email`` or ``sms``. Refer to :ref:`Channels <Marketing Message Channels>`
   * - ``channelId``
     - integer/null
     - ID of the Email, Text Message, or other Channel item that the Marketing Message sends on this Channel. ``null`` when the Channel has no item
   * - ``channelName``
     - string/null
     - **Read-only.** Name of the Channel item. ``null`` when the Channel has no item
   * - ``isEnabled``
     - boolean
     - Whether the Marketing Message uses this Channel

.. vale off

List Marketing Messages
***********************

.. vale on

Retrieves a list of Marketing Messages.

.. code-block:: php

   <?php

   //...
   $messages = $messageApi->getList($searchFilter, $start, $limit, $orderBy, $orderByDir, $publishedOnly, $minimal);

.. vale off

HTTP request
============

.. vale on

``GET /messages``

**Required permissions:** ``channel:messages:viewown`` or ``channel:messages:viewother``. With only ``channel:messages:viewown``, the list contains only the Marketing Messages that the authenticated User created.

Query parameters
----------------

.. vale off

.. list-table::
   :widths: 20 20 60
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``search``
     - string
     - String or search command to filter Marketing Messages by, such as ``is:published``, ``is:unpublished``, ``is:mine``, ``is:uncategorized``, ``ids:4,5``, or ``project:{project_name}``. Plain text matches the name
   * - ``start``
     - integer
     - Starting row for the returned Marketing Messages - defaults to 0
   * - ``limit``
     - integer
     - Maximum number of Marketing Messages to return - defaults to the list limit set in Mautic's Configuration
   * - ``orderBy``
     - string
     - Property to sort by, such as ``name`` or ``dateAdded``. Separate several properties with commas
   * - ``orderByDir``
     - string
     - Order direction - ``asc`` or ``desc``
   * - ``published``
     - boolean
     - Returns only Marketing Messages whose ``isPublished`` value is ``true``
   * - ``minimal``
     - boolean
     - Returns the Marketing Messages without ``publishUp``, ``publishDown``, ``channels``, ``category``, and ``projects``

.. vale on

.. note::

   The API library's ``getList()`` method sends its ``$publishedOnly`` argument as a ``publishedOnly`` query parameter, which this endpoint ignores. To return only Marketing Messages whose ``isPublished`` value is ``true``, send the ``published`` query parameter.

Response
========

* Returns ``200 OK`` when the request successfully retrieves the Marketing Messages list.

.. code-block:: json

   {
       "total": 2,
       "messages": [
           {
               "isPublished": true,
               "dateAdded": "2026-11-18T09:12:45+00:00",
               "dateModified": "2026-11-18T09:12:45+00:00",
               "createdBy": 1,
               "createdByUser": "Admin Mautic",
               "modifiedBy": 1,
               "modifiedByUser": "Admin Mautic",
               "id": 4,
               "name": "Spring sale",
               "description": "Announces the spring sale on each Contact's preferred Channel",
               "publishUp": null,
               "publishDown": null,
               "channels": [
                   {
                       "id": 7,
                       "channel": "email",
                       "channelId": 12,
                       "channelName": "Spring sale announcement",
                       "isEnabled": true
                   },
                   {
                       "id": 8,
                       "channel": "sms",
                       "channelId": 3,
                       "channelName": "Spring sale text",
                       "isEnabled": true
                   }
               ],
               "category": {
                   "createdByUser": "Admin Mautic",
                   "modifiedByUser": "Admin Mautic",
                   "id": 5,
                   "title": "Seasonal campaigns",
                   "alias": "seasonal-campaigns",
                   "description": null,
                   "color": null,
                   "bundle": "messages"
               },
               "projects": []
           },
           {
               "isPublished": false,
               "dateAdded": "2026-11-20T14:03:10+00:00",
               "dateModified": "2026-11-20T14:03:10+00:00",
               "createdBy": 1,
               "createdByUser": "Admin Mautic",
               "modifiedBy": 1,
               "modifiedByUser": "Admin Mautic",
               "id": 5,
               "name": "Webinar reminder",
               "description": null,
               "publishUp": null,
               "publishDown": null,
               "channels": [
                   {
                       "id": 9,
                       "channel": "email",
                       "channelId": 15,
                       "channelName": "Webinar reminder",
                       "isEnabled": true
                   },
                   {
                       "id": 10,
                       "channel": "sms",
                       "channelId": null,
                       "channelName": null,
                       "isEnabled": false
                   }
               ],
               "category": null,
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
     - Total count of Marketing Messages that match the request
   * - ``messages``
     - array
     - List of Marketing Messages

For the other properties, refer to :ref:`Marketing Message properties <get Marketing Message properties>`.

.. vale off

Create Marketing Message
************************

.. vale on

Creates a new Marketing Message.

.. code-block:: php

   <?php

   $data = [
       'name'        => 'Spring sale',               // Required
       'description' => "Announces the spring sale on each Contact's preferred Channel",
       'isPublished' => true,
       'channels'    => [
           'email' => [
               'channelId' => 12,
               'isEnabled' => true,
           ],
           'sms' => [                             // Requires an enabled SMS transport
               'channelId' => 3,
               'isEnabled' => true,
           ],
       ],
   ];

   $message = $messageApi->create($data);

.. vale off

HTTP request
============

.. vale on

``POST /messages/new``

**Required permission:** ``channel:messages:create``

.. _create Marketing Message POST parameters:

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

       Name of the Marketing Message
   * - ``description``
     - string
     - Description of the Marketing Message
   * - ``isPublished``
     - boolean
     - Marketing Message publication status. Defaults to ``true``. Requires a publish permission - refer to :ref:`Permissions <Marketing Message permissions>`
   * - ``publishUp``
     - datetime
     - Date and time when the Marketing Message becomes available. Requires a publish permission
   * - ``publishDown``
     - datetime
     - Date and time when the Marketing Message stops being available. Requires a publish permission
   * - ``channels``
     - object
     - Channels of the Marketing Message, keyed by Channel type. Each value is an object with these properties:

       * ``isEnabled`` - set to ``true`` to use the Channel. Defaults to ``false``.
       * ``channelId`` - ID of the Email, Text Message, or other Channel item. Required when ``isEnabled`` is ``true``.

       Refer to :ref:`Channels <Marketing Message Channels>`
   * - ``category``
     - integer
     - ID of the Category to assign to the Marketing Message
   * - ``projects``
     - array
     - IDs of the Projects to assign to the Marketing Message. Requires the ``project:project:associate`` permission

.. vale on

Response
========

* Returns ``201 Created`` when the request successfully creates a Marketing Message.
* Returns ``400 Bad Request`` when a value isn't valid. For example, the request has no ``name``, has an enabled Channel without a ``channelId``, or has an unavailable Channel type.

The response is a JSON object similar to :ref:`Get Marketing Message <get Marketing Message response>`. It includes an entry for each available Channel type, with ``isEnabled`` set to ``false`` for the Channel types that the request leaves out.

Properties
----------

Refer to :ref:`Marketing Message properties <get Marketing Message properties>`.

.. vale off

Create batch Marketing Messages
*******************************

.. vale on

Creates multiple Marketing Messages in a single request.

.. code-block:: php

   <?php

   $data = [
       [
           'name'     => 'Spring sale',
           'channels' => [
               'email' => ['channelId' => 12, 'isEnabled' => true],
           ],
       ],
       [
           'name'     => 'Webinar reminder',
           'channels' => [
               'email' => ['channelId' => 15, 'isEnabled' => true],
           ],
       ],
   ];

   $messages = $messageApi->createBatch($data);

.. vale off

HTTP request
============

.. vale on

``POST /messages/batch/new``

**Required permission:** ``channel:messages:create``. To update an existing Marketing Message by including its ``id``, the request also requires ``channel:messages:editown`` or ``channel:messages:editother``.

POST parameters
---------------

Pass an array of Marketing Message objects. Each object accepts the same parameters as those described in :ref:`Create Marketing Message <create Marketing Message POST parameters>`.

Response
========

* Returns ``201 Created`` when the request completes. The ``statusCodes`` array holds the result for each Marketing Message, in the order of the request.
* Each status code is ``201`` for a created Marketing Message, or ``200`` for an existing Marketing Message that the request updated.

The response contains a ``messages`` array of Marketing Message objects similar to :ref:`Get Marketing Message <get Marketing Message response>` and a ``statusCodes`` array. When any Marketing Message in the batch fails, the response also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Marketing Message properties <get Marketing Message properties>`.

.. vale off

.. _edit Marketing Message:

Edit Marketing Message
**********************

.. vale on

Edits a Marketing Message.

This operation supports ``PUT`` or ``PATCH`` depending on the desired behavior:

* ``PUT``: **full replacement**. The request creates a new Marketing Message if the ID is missing. The new Marketing Message gets the next available ID, not the ID in the URL. If the ID exists, the request replaces the existing data with the provided values. Fields you leave out of the request reset - ``description`` and ``category`` become ``null``, ``isPublished`` becomes ``false``, and each Channel you leave out of ``channels`` loses its ``channelId`` and gets an ``isEnabled`` value of ``false``.
* ``PATCH``: **partial update**. The request only updates field values based on the request data. The request fails when the Marketing Message ID doesn't exist.

.. code-block:: php

   <?php

   $id   = 4;
   $data = [
       'name'     => 'Spring sale - final week',
       'channels' => [
           'email' => [
               'channelId' => 13,
               'isEnabled' => true,
           ],
           'sms' => [
               'channelId' => 3,
               'isEnabled' => false,
           ],
       ],
   ];

   // Set to true to create a new Marketing Message if ID 4 isn't found
   $createIfNotFound = false;

   $message = $messageApi->edit($id, $data, $createIfNotFound);

.. vale off

HTTP request
============

.. vale on

* ``PUT /messages/ID/edit``: updates an existing Marketing Message or creates a new one when the ID doesn't exist.
* ``PATCH /messages/ID/edit``: updates an existing Marketing Message. The request fails when the ID doesn't exist.

**Required permissions:** ``channel:messages:editown`` or ``channel:messages:editother``. When ``PUT`` creates a new Marketing Message, the request requires ``channel:messages:create`` and ``channel:messages:editother``.

POST parameters
---------------

Accepts the same parameters as those described in :ref:`Create Marketing Message <create Marketing Message POST parameters>`. All parameters are optional for ``PATCH``. A ``PUT`` request must include ``name``.

When a ``PATCH`` request includes ``channels``, include every Channel that the Marketing Message keeps using. Mautic turns off the available Channel types that the request leaves out, but keeps their ``channelId``.

Response
========

* ``PUT``: returns ``200 OK`` when the request successfully updates the Marketing Message or ``201 Created`` when the request creates a Marketing Message.
* ``PATCH``: returns ``200 OK`` when the request successfully updates the Marketing Message or ``404 Not Found`` error when the Marketing Message ID doesn't exist.

The response is a JSON object similar to :ref:`Get Marketing Message <get Marketing Message response>`.

Properties
----------

Refer to :ref:`Marketing Message properties <get Marketing Message properties>`.

.. vale off

Edit batch Marketing Messages
*****************************

.. vale on

Edits multiple Marketing Messages in a single request. Like :ref:`Edit Marketing Message <edit Marketing Message>`, this operation supports ``PUT`` or ``PATCH``.

.. code-block:: php

   <?php

   $data = [
       [
           'id'   => 4,
           'name' => 'Spring sale - final week',
       ],
       [
           'id'          => 5,
           'description' => 'Reminds registrants one day before the webinar',
       ],
   ];

   // Set to true to create new Marketing Messages for IDs that aren't found
   $createIfNotFound = false;

   $messages = $messageApi->editBatch($data, $createIfNotFound);

.. vale off

HTTP request
============

.. vale on

* ``PUT /messages/batch/edit``: updates existing Marketing Messages or creates new ones when an ID doesn't exist.
* ``PATCH /messages/batch/edit``: updates existing Marketing Messages. The request fails for each ID that doesn't exist.

**Required permissions:** ``channel:messages:editown`` or ``channel:messages:editother``. When ``PUT`` creates a new Marketing Message, the request requires ``channel:messages:create`` and ``channel:messages:editother``.

POST parameters
---------------

Pass an array of Marketing Message objects. Each object requires an ``id`` and accepts the same parameters as those described in :ref:`Edit Marketing Message <edit Marketing Message>`.

.. warning::

   When a batch mixes IDs that exist with IDs that don't, the request fails with ``500 Internal Server Error`` and doesn't change any Marketing Message. Send only existing IDs. To create new Marketing Messages with ``PUT``, send them in a separate request.

Response
========

* Returns ``200 OK`` when the request completes. The ``statusCodes`` array holds the result for each Marketing Message, in the order of the request.
* Each status code is ``200`` for an updated Marketing Message, ``201`` for a Marketing Message that ``PUT`` created, or ``404`` for an ID that ``PATCH`` didn't find.

The response contains a ``messages`` array of Marketing Message objects similar to :ref:`Get Marketing Message <get Marketing Message response>` and a ``statusCodes`` array. When any Marketing Message in the batch fails, the response also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Marketing Message properties <get Marketing Message properties>`.

.. vale off

Delete Marketing Message
************************

.. vale on

Deletes a Marketing Message.

.. code-block:: php

   <?php

   $message = $messageApi->delete($id);

.. vale off

HTTP request
============

.. vale on

``DELETE /messages/ID/delete``

**Required permissions:** ``channel:messages:deleteown`` or ``channel:messages:deleteother``

Response
========

* Returns ``200 OK`` when the request successfully deletes the Marketing Message.
* Returns ``404 Not Found`` when no Marketing Message has the ID.

The response is a JSON object containing the data of the deleted Marketing Message, similar to :ref:`Get Marketing Message <get Marketing Message response>`. The ``id`` of the Marketing Message and of each of its Channels is ``null`` in the response because the records no longer exist.

Properties
----------

Refer to :ref:`Marketing Message properties <get Marketing Message properties>`.

.. vale off

Delete batch Marketing Messages
*******************************

.. vale on

Deletes multiple Marketing Messages in a single request.

.. code-block:: php

   <?php

   $ids      = [4, 5];
   $messages = $messageApi->deleteBatch($ids);

.. vale off

HTTP request
============

.. vale on

``DELETE /messages/batch/delete?ids=4,5``

**Required permissions:** ``channel:messages:deleteown`` or ``channel:messages:deleteother``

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

       Comma-separated list of the IDs of the Marketing Messages to delete

.. warning::

   When a batch mixes IDs that exist with IDs that don't, the request fails with ``500 Internal Server Error`` and doesn't delete any Marketing Message. Remove the IDs that don't exist before you send the request.

Response
========

* Returns ``200 OK`` when the request completes.

The response contains a ``messages`` array with the data of the deleted Marketing Messages, similar to :ref:`Get Marketing Message <get Marketing Message response>`. Unlike a single delete, each entry keeps its ``id``. When the request can't delete a Marketing Message, the response also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Marketing Message properties <get Marketing Message properties>`.
