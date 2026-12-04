.. vale off

Point Triggers
##############

.. vale on

Use this endpoint to manipulate and obtain details on Mautic's Point Triggers.

.. vale off

Permissions
***********

.. vale on

The Point Triggers API uses the ``point:triggers`` permission set. Each endpoint requires the permission listed in its section.

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - Permission
     - Description
   * - ``point:triggers:view``
     - View Point Triggers and the available trigger event types
   * - ``point:triggers:create``
     - Create new Point Triggers
   * - ``point:triggers:edit``
     - Edit Point Triggers and their trigger events
   * - ``point:triggers:delete``
     - Delete Point Triggers
   * - ``point:triggers:publish``
     - Set ``isPublished``, ``publishUp``, and ``publishDown``. Without this permission, Mautic sets ``isPublished`` to ``false`` on new Point Triggers and ignores these parameters in edit requests
   * - ``point:triggers:full``
     - Full access to all Point Trigger operations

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
   $triggerApi = $api->newApi("pointTriggers", $auth, $apiUrl);

.. vale off

Get Point Trigger
*****************

.. vale on

Retrieves an individual Point Trigger.

.. code-block:: php

   <?php

   //...
   $trigger = $triggerApi->get($id);

.. vale off

HTTP request
============

.. vale on

``GET /points/triggers/ID``

**Required permission:** ``point:triggers:view``

.. _get Point Trigger response:

Response
========

* Returns ``200 OK`` when the request successfully retrieves the Point Trigger.
* Returns ``404 Not Found`` when no Point Trigger has the ID.

.. code-block:: json

   {
       "trigger": {
           "isPublished": true,
           "dateAdded": "2026-12-04T09:12:45+00:00",
           "dateModified": "2026-12-04T09:12:45+00:00",
           "createdBy": 1,
           "createdByUser": "Admin Mautic",
           "modifiedBy": 1,
           "modifiedByUser": "Admin Mautic",
           "id": 2,
           "name": "Sales-ready Contacts",
           "category": {
               "createdByUser": "Admin Mautic",
               "modifiedByUser": "Admin Mautic",
               "id": 3,
               "title": "Lead scoring",
               "alias": "lead-scoring",
               "description": null,
               "color": null,
               "bundle": "point"
           },
           "description": "Tags Contacts who reach 50 points and sends them a follow-up Email",
           "publishUp": null,
           "publishDown": null,
           "points": 50,
           "color": "4e5d9d",
           "events": [
               {
                   "id": 1,
                   "name": "Tag as sales-ready",
                   "description": null,
                   "type": "lead.changetags",
                   "order": 1,
                   "properties": {
                       "add_tags": [
                           "sales-ready"
                       ],
                       "remove_tags": []
                   }
               },
               {
                   "id": 2,
                   "name": "Send follow-up Email",
                   "description": null,
                   "type": "email.send",
                   "order": 2,
                   "properties": {
                       "email": 1
                   }
               }
           ],
           "triggerExistingLeads": false,
           "projects": [
               {
                   "id": 4,
                   "name": "Lead scoring rollout"
               }
           ]
       }
   }

.. _get Point Trigger properties:

.. vale off

Point Trigger properties
------------------------

.. vale on

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``isPublished``
     - boolean
     - Point Trigger publication status. Mautic runs the trigger events only when this value is ``true``
   * - ``dateAdded``
     - datetime
     - Point Trigger record creation date and time
   * - ``dateModified``
     - datetime
     - Point Trigger record last modification date and time
   * - ``createdBy``
     - integer
     - ID of the User who created the Point Trigger
   * - ``createdByUser``
     - string
     - Name of the User who created the Point Trigger
   * - ``modifiedBy``
     - integer
     - ID of the User who last modified the Point Trigger
   * - ``modifiedByUser``
     - string
     - Name of the User who last modified the Point Trigger
   * - ``id``
     - integer
     - ID of the Point Trigger
   * - ``name``
     - string
     - Name of the Point Trigger
   * - ``category``
     - object/null
     - Category assigned to the Point Trigger. ``null`` when the Point Trigger has no Category
   * - ``description``
     - string/null
     - Description of the Point Trigger. ``null`` when the Point Trigger has no description
   * - ``publishUp``
     - datetime/null
     - Date and time when the Point Trigger becomes active
   * - ``publishDown``
     - datetime/null
     - Date and time when the Point Trigger stops being active
   * - ``points``
     - integer
     - Minimum number of Points a Contact must reach before Mautic runs the trigger events
   * - ``color``
     - string
     - Hex color code that Mautic uses to highlight Contacts who reach ``points``, without the leading ``#``
   * - ``events``
     - array
     - List of the trigger events that Mautic runs for the Point Trigger, sorted by ``order``. Refer to :ref:`Trigger event properties <get trigger event properties>`
   * - ``triggerExistingLeads``
     - boolean
     - Whether Mautic runs the trigger events for existing Contacts who already reach the ``points`` threshold when Mautic saves the Point Trigger with ``isPublished`` set to ``true``
   * - ``projects``
     - array
     - Projects assigned to the Point Trigger. Each item contains the ``id`` and ``name`` of a Project

.. _get trigger event properties:

Trigger event properties
------------------------

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``id``
     - integer
     - ID of the trigger event
   * - ``name``
     - string
     - Name of the trigger event
   * - ``description``
     - string/null
     - Description of the trigger event
   * - ``type``
     - string
     - Event type, such as ``email.send``. Refer to :ref:`Get Point Trigger event types <get Point Trigger event types>`
   * - ``order``
     - integer
     - Position of the trigger event in the Point Trigger, starting at ``1``
   * - ``properties``
     - object/array
     - Settings for the event type, such as the ID of the Email to send. An empty array ``[]`` when the event has no settings

.. vale off

List Point Triggers
*******************

.. vale on

Retrieves a list of Point Triggers.

.. code-block:: php

   <?php

   //...
   $triggers = $triggerApi->getList($searchFilter, $start, $limit, $orderBy, $orderByDir, $publishedOnly, $minimal);

.. vale off

HTTP request
============

.. vale on

``GET /points/triggers``

**Required permission:** ``point:triggers:view``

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
     - String or search command to filter Point Triggers, such as ``ids:3,4``
   * - ``start``
     - integer
     - Starting row for the returned Point Triggers - defaults to 0
   * - ``limit``
     - integer
     - Maximum number of Point Triggers to return - defaults to the list limit set in Mautic's Configuration
   * - ``orderBy``
     - string
     - Column to sort by. Any column in the response is valid.

       **Note**: convert ``camelCase`` properties to ``snake_case``. For example, ``dateAdded`` becomes ``date_added``
   * - ``orderByDir``
     - string
     - Order direction - ``asc`` or ``desc``
   * - ``published``
     - boolean
     - Returns only Point Triggers whose ``isPublished`` value is ``true``
   * - ``minimal``
     - boolean
     - Returns each Point Trigger without its ``publishUp``, ``publishDown``, ``points``, ``color``, ``events``, ``triggerExistingLeads``, and ``projects`` properties

Response
========

* Returns ``200 OK`` when the request successfully retrieves the Point Triggers list.

.. code-block:: json

   {
       "total": 1,
       "triggers": [
           {
               "isPublished": true,
               "dateAdded": "2026-12-04T09:12:45+00:00",
               "dateModified": "2026-12-04T09:12:45+00:00",
               "createdBy": 1,
               "createdByUser": "Admin Mautic",
               "modifiedBy": 1,
               "modifiedByUser": "Admin Mautic",
               "id": 2,
               "name": "Sales-ready Contacts",
               "category": null,
               "description": "Tags Contacts who reach 50 points and sends them a follow-up Email",
               "publishUp": null,
               "publishDown": null,
               "points": 50,
               "color": "4e5d9d",
               "events": [
                   {
                       "id": 1,
                       "name": "Tag as sales-ready",
                       "description": null,
                       "type": "lead.changetags",
                       "order": 1,
                       "properties": {
                           "add_tags": [
                               "sales-ready"
                           ],
                           "remove_tags": []
                       }
                   }
               ],
               "triggerExistingLeads": false,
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
     - Total count of Point Triggers
   * - ``triggers``
     - array
     - List of Point Triggers

For the other properties, refer to :ref:`Point Trigger properties <get Point Trigger properties>`.

.. vale off

Create Point Trigger
********************

.. vale on

Creates a new Point Trigger.

.. code-block:: php

   <?php

   $data = [
       'name'                 => 'Sales-ready Contacts',    // Required
       'description'          => 'Tags Contacts who reach 50 points and sends them a follow-up Email',
       'points'               => 50,
       'color'                => '4e5d9d',
       'triggerExistingLeads' => false,
       'events'               => [
           [
               'name'       => 'Tag as sales-ready',
               'type'       => 'lead.changetags',
               'properties' => [
                   'add_tags'    => ['sales-ready'],
                   'remove_tags' => [],
               ],
           ],
           [
               'name'       => 'Send follow-up Email',
               'type'       => 'email.send',
               'properties' => [
                   'email' => 1,
               ],
           ],
       ],
   ];

   $trigger = $triggerApi->create($data);

.. vale off

HTTP request
============

.. vale on

``POST /points/triggers/new``

**Required permission:** ``point:triggers:create``

.. _create Point Trigger POST parameters:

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

       Name of the Point Trigger
   * - ``description``
     - string
     - Description of the Point Trigger
   * - ``category``
     - integer
     - ID of the Category to assign to the Point Trigger
   * - ``points``
     - integer
     - Minimum number of Points a Contact must reach before Mautic runs the trigger events. Defaults to ``0``
   * - ``group``
     - integer
     - ID of the Point Group whose score the Point Trigger measures. When not set, the Point Trigger uses the Contact's total Points. The response doesn't include this property, and you can't remove the Point Group from a Point Trigger through the API
   * - ``color``
     - string
     - Hex color code, without the leading ``#``, that Mautic uses to highlight Contacts who reach ``points``. Defaults to ``a0acb8``
   * - ``triggerExistingLeads``
     - boolean
     - Set to ``true`` to run the trigger events for existing Contacts who already reach the ``points`` threshold when Mautic saves the Point Trigger with ``isPublished`` set to ``true``. Defaults to ``false``
   * - ``isPublished``
     - boolean
     - Publication status of the Point Trigger. Defaults to ``true``. Requires ``point:triggers:publish``
   * - ``publishUp``
     - datetime
     - Date and time when the Point Trigger becomes active. Requires ``point:triggers:publish``
   * - ``publishDown``
     - datetime
     - Date and time when the Point Trigger stops being active. Requires ``point:triggers:publish``
   * - ``projects``
     - array
     - IDs of the Projects to assign to the Point Trigger. Requires the ``project:project:associate`` permission
   * - ``events``
     - array
     - List of trigger events to add to the Point Trigger. Mautic sets each event's ``order`` from its position in the list. Refer to :ref:`Trigger event parameters <trigger event parameters>`

.. _trigger event parameters:

Trigger event parameters
------------------------

Each item in the ``events`` array accepts these parameters:

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``id``
     - integer
     - ID of an existing trigger event to update. Leave it out to add a new event. The request fails with ``404 Not Found`` when no trigger event has the ID
   * - ``name``
     - string
     - Name of the trigger event
   * - ``description``
     - string
     - Description of the trigger event
   * - ``type``
     - string
     - Event type, such as ``email.send``. Refer to :ref:`Get Point Trigger event types <get Point Trigger event types>`
   * - ``properties``
     - object
     - Settings for the event type, such as ``{"email": 1}`` for ``email.send``

Response
========

* Returns ``201 Created`` when the request successfully creates the Point Trigger.

The response is a JSON object similar to :ref:`Get Point Trigger <get Point Trigger response>`.

Properties
----------

Refer to :ref:`Point Trigger properties <get Point Trigger properties>`.

.. vale off

Create batch Point Triggers
***************************

.. vale on

Creates multiple Point Triggers in a single request.

.. code-block:: php

   <?php

   $data = [
       [
           'name'   => 'Sales-ready Contacts',
           'points' => 50,
       ],
       [
           'name'   => 'Highly engaged Contacts',
           'points' => 100,
       ],
   ];

   $triggers = $triggerApi->createBatch($data);

.. vale off

HTTP request
============

.. vale on

``POST /points/triggers/batch/new``

**Required permission:** ``point:triggers:create``

POST parameters
---------------

Pass an array of Point Trigger objects. Each Point Trigger object accepts the same parameters as those described in :ref:`Create Point Trigger <create Point Trigger POST parameters>`.

Response
========

* Returns ``201 Created`` when the request completes. The ``statusCodes`` array holds the result for each Point Trigger, in the order of the request.
* Each status code is ``201`` for a created Point Trigger, or an error code for a Point Trigger that the request couldn't create.

The response contains a ``triggers`` array of Point Trigger objects similar to :ref:`Get Point Trigger <get Point Trigger response>` and a ``statusCodes`` array. When any Point Trigger in the batch fails, the response also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Point Trigger properties <get Point Trigger properties>`.

.. vale off

.. _edit Point Trigger:

Edit Point Trigger
******************

.. vale on

Edits a Point Trigger.

This operation supports ``PUT`` or ``PATCH`` depending on the desired behavior:

* ``PUT``: **full replacement**. The request creates a new Point Trigger if the ID is missing. The new Point Trigger gets the next available ID, not the ID in the URL. If the ID exists, the request clears all existing data and replaces it with the provided values. Fields you leave out of the request reset - for example, ``description`` becomes ``null``, ``category`` becomes ``null``, ``isPublished`` becomes ``false``, and ``color`` becomes ``a0acb8``.
* ``PATCH``: **partial update**. The request only updates field values based on the request data. The request fails when the Point Trigger ID doesn't exist.

.. code-block:: php

   <?php

   $id   = 2;
   $data = [
       'name'                 => 'Sales-ready Contacts',
       'description'          => 'Tags Contacts who reach 75 points and sends them a demo invitation',
       'points'               => 75,
       'color'                => 'e5a50a',
       'isPublished'          => true,
       'triggerExistingLeads' => false,
       'events'               => [
           [
               'id'         => 1,
               'name'       => 'Tag as sales-ready',
               'type'       => 'lead.changetags',
               'properties' => [
                   'add_tags'    => ['sales-ready'],
                   'remove_tags' => ['nurture'],
               ],
           ],
           [
               'name'       => 'Send demo invitation',
               'type'       => 'email.send',
               'properties' => [
                   'email' => 2,
               ],
           ],
       ],
   ];

   // Create a new Point Trigger if ID 2 isn't found
   $createIfNotFound = true;

   $trigger = $triggerApi->edit($id, $data, $createIfNotFound);

.. vale off

HTTP request
============

.. vale on

* ``PUT /points/triggers/ID/edit``: updates an existing Point Trigger or creates a new one when the ID doesn't exist.
* ``PATCH /points/triggers/ID/edit``: updates an existing Point Trigger. The request fails when the ID doesn't exist.

**Required permission:** ``point:triggers:edit``. When ``PUT`` creates a new Point Trigger, the request also requires ``point:triggers:create``.

POST parameters
---------------

Accepts the same parameters as those described in :ref:`Create Point Trigger <create Point Trigger POST parameters>`. All parameters are optional for ``PATCH``. A ``PUT`` request that updates an existing Point Trigger must include ``points`` and ``triggerExistingLeads``, and also ``group`` when the Point Trigger has a Point Group. Otherwise it fails with ``500 Internal Server Error``.

To update an existing trigger event, include its ``id`` in the event object. To add a trigger event, leave out the ``id``.

.. warning::

   Neither ``PUT`` nor ``PATCH`` deletes the trigger events that the request leaves out. After a ``PUT`` request, the response doesn't list those events, but Mautic keeps them and returns them in later requests.

Response
========

* ``PUT``: returns ``200 OK`` when the request successfully updates the Point Trigger or ``201 Created`` when the request creates a Point Trigger.
* ``PATCH``: returns ``200 OK`` when the request successfully updates the Point Trigger or ``404 Not Found`` error when the Point Trigger ID doesn't exist.

The response is a JSON object similar to :ref:`Get Point Trigger <get Point Trigger response>`.

Properties
----------

Refer to :ref:`Point Trigger properties <get Point Trigger properties>`.

.. vale off

Edit batch Point Triggers
*************************

.. vale on

Edits multiple Point Triggers in a single request. Like :ref:`Edit Point Trigger <edit Point Trigger>`, this operation supports ``PUT`` or ``PATCH``.

.. code-block:: php

   <?php

   $data = [
       [
           'id'     => 3,
           'points' => 75,
       ],
       [
           'id'     => 4,
           'points' => 150,
       ],
   ];

   // Set to true to create new Point Triggers for IDs that aren't found
   $createIfNotFound = false;

   $triggers = $triggerApi->editBatch($data, $createIfNotFound);

.. vale off

HTTP request
============

.. vale on

* ``PUT /points/triggers/batch/edit``: updates existing Point Triggers or creates new ones when an ID doesn't exist.
* ``PATCH /points/triggers/batch/edit``: updates existing Point Triggers. The request fails for each ID that doesn't exist.

When the request mixes IDs of existing Point Triggers with IDs that don't exist, it fails with ``500 Internal Server Error``. Mautic doesn't change any Point Trigger.

**Required permission:** ``point:triggers:edit``. When ``PUT`` creates a new Point Trigger, the request also requires ``point:triggers:create``.

POST parameters
---------------

Pass an array of Point Trigger objects. Each Point Trigger object requires an ``id`` and accepts the same parameters as those described in :ref:`Edit Point Trigger <edit Point Trigger>`.

Response
========

* Returns ``200 OK`` when the request completes. The ``statusCodes`` array holds the result for each Point Trigger, in the order of the request.
* Each status code is ``200`` for an updated Point Trigger, ``201`` for a Point Trigger that ``PUT`` created, or ``404`` for an ID that ``PATCH`` didn't find.

The response contains a ``triggers`` array of Point Trigger objects similar to :ref:`Get Point Trigger <get Point Trigger response>` and a ``statusCodes`` array. When any Point Trigger in the batch fails, the response also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Point Trigger properties <get Point Trigger properties>`.

.. vale off

Delete Point Trigger
********************

.. vale on

Deletes a Point Trigger and its trigger events.

.. code-block:: php

   <?php

   $trigger = $triggerApi->delete($id);

.. vale off

HTTP request
============

.. vale on

``DELETE /points/triggers/ID/delete``

**Required permission:** ``point:triggers:delete``

Response
========

* Returns ``200 OK`` when the request successfully deletes the Point Trigger.
* Returns ``404 Not Found`` when no Point Trigger has the ID.

The response is a JSON object containing the data of the deleted Point Trigger, similar to :ref:`Get Point Trigger <get Point Trigger response>`. The ``id`` in the response is ``null`` because the Point Trigger no longer exists.

Properties
----------

Refer to :ref:`Point Trigger properties <get Point Trigger properties>`.

.. vale off

Delete batch Point Triggers
***************************

.. vale on

Deletes multiple Point Triggers in a single request.

.. code-block:: php

   <?php

   $ids      = [3, 4];
   $triggers = $triggerApi->deleteBatch($ids);

.. vale off

HTTP request
============

.. vale on

``DELETE /points/triggers/batch/delete?ids=3,4``

**Required permission:** ``point:triggers:delete``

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

       Comma-separated list of the IDs of the Point Triggers to delete

Response
========

* Returns ``200 OK`` when the request completes.
* Returns ``500 Internal Server Error`` when the request mixes IDs of existing Point Triggers with IDs that don't exist. Mautic doesn't delete any Point Trigger.

The response contains a ``triggers`` array with the data of the deleted Point Triggers, similar to :ref:`Get Point Trigger <get Point Trigger response>`. When the request can't delete a Point Trigger, the response also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Point Trigger properties <get Point Trigger properties>`.

.. vale off

Delete Point Trigger events
***************************

.. vale on

Requests the removal of one or more trigger events from a Point Trigger. The following example requests the removal of the trigger events with IDs 1 and 2.

.. warning::

   Mautic doesn't save the removal. The response leaves the trigger events out of ``events``, but Mautic keeps them and returns them in later requests. To delete a trigger event, edit the Point Trigger in Mautic and remove the event there.

.. code-block:: php

   <?php

   $trigger = $triggerApi->deleteTriggerEvents($triggerId, [1, 2]);

.. vale off

HTTP request
============

.. vale on

``DELETE /points/triggers/ID/events/delete?events[]=1&events[]=2``

**Required permission:** ``point:triggers:edit``

Query parameters
----------------

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``events``
     - array
     - **Required.**

       IDs of the trigger events to remove

Response
========

* Returns ``200 OK`` with the Point Trigger, leaving the requested trigger events out of ``events``.
* Returns ``400 Bad Request`` when the request doesn't pass ``events`` as an array.
* Returns ``404 Not Found`` when no Point Trigger has the ID.

The response is a JSON object similar to :ref:`Get Point Trigger <get Point Trigger response>`, but it leaves out properties whose value is ``null``, such as ``publishUp`` and ``publishDown``.

Properties
----------

Refer to :ref:`Point Trigger properties <get Point Trigger properties>`.

.. vale off

.. _get Point Trigger event types:

Get Point Trigger event types
*****************************

.. vale on

Retrieves the trigger event types that you can use as the ``type`` of a trigger event.

.. code-block:: php

   <?php

   //...
   $eventTypes = $triggerApi->getEventTypes();

.. vale off

HTTP request
============

.. vale on

``GET /points/triggers/events/types``

**Required permission:** ``point:triggers:view``

Response
========

* Returns ``200 OK`` when the request successfully retrieves the event types.

.. code-block:: json

   {
       "eventTypes": {
           "lead.changestage": "Change contact's stage",
           "campaign.changecampaign": "Modify contact's campaigns",
           "lead.changelists": "Modify contact's segments",
           "lead.changetags": "Modify contact's tags",
           "plugin.leadpush": "Push contact to integration",
           "email.send": "Send an email",
           "email.send_to_user": "Send an email to user"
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
   * - ``eventTypes``
     - object
     - Available trigger event types. Each key is an event type and each value is its label. Plugins can add event types
