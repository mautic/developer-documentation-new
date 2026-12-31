Roles
#####

Use this endpoint to manipulate and obtain details on Mautic's Roles.

.. vale off

Permissions
***********

.. vale on

The Roles API uses the ``user:roles`` permission set. Each endpoint requires the permission listed in its section.

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - Permission
     - Description
   * - ``user:roles:view``
     - View Roles
   * - ``user:roles:create``
     - Create new Roles
   * - ``user:roles:edit``
     - Edit Roles
   * - ``user:roles:delete``
     - Delete Roles
   * - ``user:roles:full``
     - Full access to all Role operations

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
   $roleApi  = $api->newApi("roles", $auth, $apiUrl);

.. vale off

Get Role
********

.. vale on

Retrieves an individual Role.

.. code-block:: php

   <?php

   //...
   $role = $roleApi->get($id);

.. vale off

HTTP request
============

.. vale on

``GET /roles/ID``

**Required permission:** ``user:roles:view``

.. _get Role response:

Response
========

* Returns ``200 OK`` when the request successfully retrieves the Role.

.. code-block:: json

   {
       "role": {
           "isPublished": true,
           "dateAdded": "2026-11-18T09:12:45+00:00",
           "dateModified": "2026-11-18T09:12:45+00:00",
           "createdBy": 1,
           "createdByUser": "Admin Mautic",
           "modifiedBy": 1,
           "modifiedByUser": "Admin Mautic",
           "id": 3,
           "name": "Sales team",
           "description": "Access to Emails",
           "isAdmin": false,
           "rawPermissions": {
               "email:emails": [
                   "viewown",
                   "viewother"
               ]
           }
       }
   }

.. _get Role properties:

Role properties
---------------

The ``dateAdded``, ``dateModified``, ``createdBy``, ``createdByUser``, ``modifiedBy``, and ``modifiedByUser`` properties are ``null`` for the Administrator Role that Mautic creates during installation.

.. vale off

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``isPublished``
     - boolean
     - **Read-only.** Role publication status. The API returns this property, but you can't set it in a request
   * - ``dateAdded``
     - datetime/null
     - Role record creation date and time
   * - ``dateModified``
     - datetime/null
     - Date and time when Mautic created the Role record. Edits don't update this value
   * - ``createdBy``
     - integer/null
     - ID of the User who created the Role
   * - ``createdByUser``
     - string/null
     - Name of the User who created the Role
   * - ``modifiedBy``
     - integer/null
     - ID of the User who last modified the Role
   * - ``modifiedByUser``
     - string/null
     - Name of the User who last modified the Role
   * - ``id``
     - integer
     - ID of the Role
   * - ``name``
     - string
     - Name of the Role
   * - ``description``
     - string/null
     - Description of the Role. ``null`` when the Role has no description
   * - ``isAdmin``
     - boolean
     - Admin status - ``true`` if the Role has full system access
   * - ``rawPermissions``
     - object/array/null
     - Permissions saved for the Role. Each key is a permission set, such as ``email:emails``, and each value is a list of permission levels for that set, such as ``viewown``. The value is an empty array ``[]`` when the Role has an empty permission list, and ``null`` when no request has set permissions

.. vale on

.. vale off

List Roles
**********

.. vale on

Retrieves a list of Roles.

.. code-block:: php

   <?php

   //...
   $roles = $roleApi->getList($searchFilter, $start, $limit, $orderBy, $orderByDir);

The API library's ``$publishedOnly`` argument sends a ``publishedOnly`` parameter, which Mautic ignores, so it doesn't filter the list. To filter the list by ``isPublished``, send the ``published`` query parameter to ``GET /roles``.

.. vale off

HTTP request
============

.. vale on

``GET /roles``

**Required permission:** ``user:roles:view``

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
     - String or search command to filter Roles, such as ``name:Sales`` or ``is:admin``
   * - ``start``
     - integer
     - Starting row for the returned Roles - defaults to 0
   * - ``limit``
     - integer
     - Maximum number of Roles to return - defaults to the list limit set in Mautic's Configuration
   * - ``orderBy``
     - string
     - Property to sort by, written as it appears in the response, such as ``name``, ``dateAdded``, or ``isAdmin``. A ``snake_case`` column name, such as ``date_added``, fails with ``500 Internal Server Error``
   * - ``orderByDir``
     - string
     - Order direction - ``asc`` or ``desc``
   * - ``published``
     - boolean
     - Returns only Roles whose ``isPublished`` value is ``true``
   * - ``minimal``
     - boolean
     - Accepted for consistency with other list endpoints. It doesn't change the Roles in the response

Response
========

* Returns ``200 OK`` when the request successfully retrieves the Roles list.

.. code-block:: json

   {
       "total": 2,
       "roles": [
           {
               "isPublished": true,
               "dateAdded": null,
               "dateModified": null,
               "createdBy": null,
               "createdByUser": null,
               "modifiedBy": null,
               "modifiedByUser": null,
               "id": 1,
               "name": "Administrator",
               "description": "Full system access",
               "isAdmin": true,
               "rawPermissions": null
           },
           {
               "isPublished": true,
               "dateAdded": "2026-11-18T09:12:45+00:00",
               "dateModified": "2026-11-18T09:12:45+00:00",
               "createdBy": 1,
               "createdByUser": "Admin Mautic",
               "modifiedBy": 1,
               "modifiedByUser": "Admin Mautic",
               "id": 3,
               "name": "Sales team",
               "description": "Access to Emails",
               "isAdmin": false,
               "rawPermissions": {
                   "email:emails": [
                       "viewown",
                       "viewother"
                   ]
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
     - Total count of Roles
   * - ``roles``
     - array
     - List of Roles

For the other properties, refer to :ref:`Role properties <get Role properties>`.

.. vale off

Create Role
***********

.. vale on

Creates a new Role.

.. code-block:: php

   <?php

   $data = [
       'name'           => 'Sales team',              // Required
       'description'    => 'Access to Emails',
       'isAdmin'        => false,
       'rawPermissions' => [
           'email:emails' => [
               'viewown',
               'viewother',
           ],
       ],
   ];

   $role = $roleApi->create($data);

.. vale off

HTTP request
============

.. vale on

``POST /roles/new``

**Required permission:** ``user:roles:create``

.. _create Role POST parameters:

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

       Name of the Role
   * - ``description``
     - string
     - Description of the Role
   * - ``isAdmin``
     - boolean
     - Admin status - set to ``true`` to give the Role full system access. Defaults to ``false``
   * - ``rawPermissions``
     - object
     - Permissions to grant to the Role. Each key is a permission set, such as ``email:emails``, and each value is a list of permission levels, such as ``["viewown", "viewother"]``

.. note::

   When ``isAdmin`` is ``true``, the Role has full system access. Mautic saves and returns ``rawPermissions``, but doesn't grant those permissions.

Response
========

* Returns ``201 Created`` when the request successfully creates a Role.

The response is a JSON object similar to :ref:`Get Role <get Role response>`.

Properties
----------

Refer to :ref:`Role properties <get Role properties>`.

.. vale off

.. _create batch Roles:

Create batch Roles
******************

.. vale on

Creates multiple Roles in a single request.

.. code-block:: php

   <?php

   $data = [
       [
           'name'        => 'Sales team',
           'description' => 'Access to Emails',
       ],
       [
           'name'        => 'Support team',
           'description' => 'Access to Contacts',
       ],
   ];

   $roles = $roleApi->createBatch($data);

.. vale off

HTTP request
============

.. vale on

``POST /roles/batch/new``

**Required permission:** ``user:roles:create``

POST parameters
---------------

Pass an array of Role objects. Each Role object accepts the same parameters as those described in :ref:`Create Role <create Role POST parameters>`.

Response
========

* Returns ``201 Created`` when the request completes. The ``statusCodes`` array holds the result for each Role, in the order of the request.
* Each status code is ``201`` for a created Role, or an error code for a Role that the request couldn't create.

This endpoint always creates new Roles, even when a Role object includes an ``id``. To update existing Roles, use :ref:`Edit batch Roles <edit batch Roles>`.

The response contains a ``roles`` array of Role objects similar to :ref:`Get Role <get Role response>`, a ``statusCodes`` array, and an ``errors`` object when any Role in the batch fails.

Properties
----------

Refer to :ref:`Role properties <get Role properties>`.

.. vale off

.. _edit Role:

Edit Role
*********

.. vale on

Edits a Role.

This operation supports ``PUT`` or ``PATCH`` depending on the desired behavior:

* ``PUT``: **full replacement**. The request creates a new Role if the ID is missing. The new Role gets the next available ID, not the ID in the URL. If the ID exists, the request clears all existing data and replaces it with the provided values. Fields you leave out of the request reset - for example, ``description`` becomes ``null``.
* ``PATCH``: **partial update**. The request only updates field values based on the request data. The request fails when the Role ID doesn't exist.

.. code-block:: php

   <?php

   $id   = 3;
   $data = [
       'name'           => 'Sales team',
       'description'    => 'Access to Emails and Assets',
       'isAdmin'        => false,
       'rawPermissions' => [
           'email:emails' => [
               'viewown',
               'viewother',
           ],
           'asset:assets' => [
               'viewown',
               'viewother',
           ],
       ],
   ];

   // Create a new Role if ID 3 isn't found
   $createIfNotFound = true;

   $role = $roleApi->edit($id, $data, $createIfNotFound);

.. vale off

HTTP request
============

.. vale on

* ``PUT /roles/ID/edit``: updates an existing Role or creates a new one when the ID doesn't exist.
* ``PATCH /roles/ID/edit``: updates an existing Role. The request fails when the ID doesn't exist.

**Required permission:** ``user:roles:edit``. When ``PUT`` creates a new Role, the request also requires ``user:roles:create``.

POST parameters
---------------

Accepts the same parameters as those described in :ref:`Create Role <create Role POST parameters>`. All parameters are optional for ``PATCH``. A ``PUT`` request that updates an existing Role must include ``isAdmin``, otherwise it fails with ``500 Internal Server Error``.

.. warning::

   Include ``rawPermissions`` in every edit request. Each edit removes the Role's current permissions and grants only the permissions in the request. When the request leaves out ``rawPermissions``, the Role loses its permissions, but the response still shows the previous ``rawPermissions`` value.

.. note::

   When ``isAdmin`` is ``true``, the Role has full system access. Mautic saves and returns ``rawPermissions``, but doesn't grant those permissions.

Response
========

* ``PUT``: returns ``200 OK`` when the request successfully updates the Role or ``201 Created`` when the request creates a Role.
* ``PATCH``: returns ``200 OK`` when the request successfully updates the Role or ``404 Not Found`` error when the Role ID doesn't exist.

The response is a JSON object similar to :ref:`Get Role <get Role response>`.

Properties
----------

Refer to :ref:`Role properties <get Role properties>`.

.. vale off

.. _edit batch Roles:

Edit batch Roles
****************

.. vale on

Edits multiple Roles in a single request. Like :ref:`Edit Role <edit Role>`, this operation supports ``PUT`` or ``PATCH``.

.. code-block:: php

   <?php

   $data = [
       [
           'id'             => 3,
           'description'    => 'Access to Emails and Assets',
           'rawPermissions' => [
               'email:emails' => ['viewown', 'viewother'],
               'asset:assets' => ['viewown', 'viewother'],
           ],
       ],
       [
           'id'             => 4,
           'description'    => 'Access to Contacts and Segments',
           'rawPermissions' => [
               'lead:leads' => ['viewown', 'viewother'],
               'lead:lists' => ['viewown', 'viewother'],
           ],
       ],
   ];

   // false sends a PATCH request, and true sends a PUT request
   $createIfNotFound = false;

   $roles = $roleApi->editBatch($data, $createIfNotFound);

.. vale off

HTTP request
============

.. vale on

* ``PUT /roles/batch/edit``: replaces the data of existing Roles, and creates a new Role for each ID that doesn't exist.
* ``PATCH /roles/batch/edit``: updates the field values of existing Roles. Mautic skips each ID that doesn't exist.

**Required permission:** ``user:roles:edit``. When ``PUT`` creates a new Role, the request also requires ``user:roles:create``.

.. warning::

   Include ``isAdmin`` in every Role object of a ``PUT`` request. When an object leaves out ``isAdmin``, the request fails with ``500 Internal Server Error``, but Mautic has already saved the Roles listed before that object.

POST parameters
---------------

Pass an array of Role objects. Each Role object requires an ``id`` and accepts the same parameters as those described in :ref:`Edit Role <edit Role>`, including the requirements for ``isAdmin`` and ``rawPermissions``.

Response
========

* Returns ``200 OK`` when the request completes. The ``statusCodes`` array holds the result for each Role, in the order of the request.
* Each status code is ``200`` for an updated Role, or ``201`` for a Role that a ``PUT`` request creates. A Role that the request couldn't save gets an error code. The error code is ``400`` for a Role object without an ``id``, and ``404`` for an ID that doesn't exist in a ``PATCH`` request.

The response contains a ``roles`` array of Role objects similar to :ref:`Get Role <get Role response>`, a ``statusCodes`` array, and an ``errors`` object when any Role in the batch fails.

When a Role fails validation, for example because ``name`` is empty, Mautic doesn't save it. The ``roles`` array still lists that Role with the values from the request. Use ``statusCodes`` or ``errors`` to find the Roles that Mautic didn't save.

Properties
----------

Refer to :ref:`Role properties <get Role properties>`.

.. vale off

Delete Role
***********

.. vale on

Deletes a Role. You can't delete a Role that's assigned to one or more Users. Assign those Users to another Role first.

.. code-block:: php

   <?php

   $role = $roleApi->delete($id);

.. vale off

HTTP request
============

.. vale on

``DELETE /roles/ID/delete``

**Required permission:** ``user:roles:delete``

Response
========

* Returns ``200 OK`` when the request successfully deletes the Role.
* Returns ``428 Precondition Required`` when Users are still assigned to the Role. Mautic doesn't delete the Role.

The response is a JSON object containing the data of the deleted Role, similar to :ref:`Get Role <get Role response>`. The ``id`` in the response is ``null`` because the Role no longer exists.

Properties
----------

Refer to :ref:`Role properties <get Role properties>`.

.. vale off

Delete batch Roles
******************

.. vale on

Deletes multiple Roles in a single request.

.. code-block:: php

   <?php

   $ids   = [3, 4];
   $roles = $roleApi->deleteBatch($ids);

.. vale off

HTTP request
============

.. vale on

``DELETE /roles/batch/delete?ids=3,4``

**Required permission:** ``user:roles:delete``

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

       Comma-separated list of the IDs of the Roles to delete

.. warning::

   Include only IDs of Roles that have no Users assigned. When the request reaches a Role that still has Users, it fails with ``428 Precondition Required``, and the error message names that Role. Mautic has already deleted the Roles listed before that Role, and doesn't delete that Role or the Roles listed after it.

Response
========

* Returns ``200 OK`` when the request completes. Mautic deletes the Roles that exist and skips each ID that doesn't exist.
* Returns ``428 Precondition Required`` when a Role in the request still has Users assigned.

The response contains a ``roles`` array with the data of the deleted Roles, similar to :ref:`Get Role <get Role response>`. When you don't have permission to delete a Role, Mautic doesn't delete it. The ``roles`` array still lists that Role, and the response also contains an ``errors`` object with a ``403`` error for it.

Properties
----------

Refer to :ref:`Role properties <get Role properties>`.
