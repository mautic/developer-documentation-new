Files
#####

Use this endpoint to list, upload, and delete files in Mautic's image directory and Asset upload directory. For example, upload a file to the Asset upload directory, then pass the returned filename as the ``file`` parameter when you :ref:`create a local Asset <rest_api/assets:Create Asset>`.

.. vale off

Permissions
***********

.. vale on

The Files API doesn't use a permission set. Any User who can authenticate to the API can list, upload, and delete files in both directories.

.. _files directories:

Directories
***********

Each request names a directory in its path, shown as ``DIR`` in the request paths below. ``DIR`` accepts these values:

* ``images`` - the image directory, ``media/images`` by default. Files in this directory have public URLs.
* ``media`` - the Asset upload directory, ``media/files`` by default. Change this directory under **Configuration > Asset Settings**.

To work with a subdirectory, add the ``subdir`` parameter to the request, such as ``GET /files/images?subdir=logos``. Mautic removes any character other than letters, digits, and ``/`` from the ``subdir`` value.

Alternatively, append the subdirectory to ``DIR`` with a dot, such as ``GET /files/images.logos``. Mautic reads the dot notation only when the request has no ``subdir`` parameter.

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
   $filesApi = $api->newApi("files", $auth, $apiUrl);

The ``files`` context starts in the root of the ``images`` directory. To work with another directory, call ``setFolder()`` with the directory, such as ``media``, or with a subdirectory path, such as ``images/logos``. The context keeps that folder for later calls.

.. vale off

List files
**********

.. vale on

Retrieves the names of the files and subdirectories in a directory.

.. code-block:: php

   <?php

   // List the root of the images directory
   $files = $filesApi->getList();

   // List the logos subdirectory of the images directory
   $filesApi->setFolder('images/logos');
   $files = $filesApi->getList();

   // List the Asset upload directory
   $filesApi->setFolder('media');
   $files = $filesApi->getList();

.. vale off

HTTP request
============

.. vale on

``GET /files/DIR``

Replace ``DIR`` with ``images`` or ``media``, as :ref:`Directories <files directories>` describes. For example:

* ``GET /files/images`` lists the root of the image directory.
* ``GET /files/images?subdir=logos`` lists the ``logos`` subdirectory of the image directory.
* ``GET /files/media`` lists the root of the Asset upload directory.

**Required permission:** none

Query parameters
----------------

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``subdir``
     - string
     - Subdirectory to list, relative to ``DIR``, such as ``logos``

Response
========

* Returns ``200 OK`` when the request successfully retrieves the list.
* Returns ``406 Not Acceptable`` when ``DIR`` isn't ``images`` or ``media``, or when the subdirectory doesn't exist.

.. code-block:: json

   {
       "files": {
           "3": "4f2c8e1a9b7d3c6e5f0a1b2c3d4e5f60.png",
           "4": "9a8b7c6d5e4f3a2b1c0d9e8f7a6b5c4d.jpg",
           "5": "logos"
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
   * - ``files``
     - object/array
     - Names of the files and subdirectories in the directory, in alphabetical order. The keys are numeric strings, so the value is a JSON object rather than a list. Hidden files - names that start with a dot - aren't included. The value is an empty array ``[]`` when the directory is empty

.. vale off

Create file
***********

.. vale on

Uploads a file to a directory. Mautic gives the stored file a random name with the file's extension.

.. code-block:: php

   <?php

   $data = [
       'file' => dirname(__DIR__).'/mauticlogo.png', // Required. Path to an existing local file
   ];

   // Upload to the root of the images directory
   $response = $filesApi->create($data);

   // Upload to the logos subdirectory of the images directory
   $filesApi->setFolder('images/logos');
   $response = $filesApi->create($data);

   // Upload to the Asset upload directory
   $filesApi->setFolder('media');
   $response = $filesApi->create($data);

.. vale off

HTTP request
============

.. vale on

``POST /files/DIR/new``

Replace ``DIR`` with ``images`` or ``media``, as :ref:`Directories <files directories>` describes.

**Required permission:** none

POST parameters
---------------

Send the request as ``multipart/form-data``.

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``file``
     - file
     - **Required.**

       File to upload. Its extension must be in the **Allowed file extensions** setting under **Configuration > Asset Settings**. Mautic detects the extension from the file's content and falls back to the extension in the filename
   * - ``subdir``
     - string
     - Subdirectory to upload to, relative to ``DIR``. Mautic creates the last level of the path when it doesn't exist, so its parent directories must already exist

Response
========

* Returns ``200 OK`` when the request successfully uploads the file.
* Returns ``406 Not Acceptable`` when the request has no file or the file's extension isn't allowed.
* Returns ``406 Not Acceptable`` when ``DIR`` isn't ``images`` or ``media``, or when Mautic can't create the subdirectory.

.. code-block:: json

   {
       "file": {
           "link": "https://example.com:443/media/images/2b91c4d7e8f9a0b1c2d3e4f5a6b7c8d9.png",
           "name": "2b91c4d7e8f9a0b1c2d3e4f5a6b7c8d9.png"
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
   * - ``link``
     - string
     - URL of the uploaded image. The response includes ``link`` only for uploads to the ``images`` directory. The URL always includes the port, and repeats it when Mautic runs on a non-default port. For an upload to a subdirectory, the URL leaves out the subdirectory
   * - ``name``
     - string
     - New name of the uploaded file. Use this name to delete the file or to create a local Asset from it

.. vale off

Delete file
***********

.. vale on

Deletes a file from a directory. You can't delete a subdirectory with this endpoint.

.. code-block:: php

   <?php

   // Delete a file from the root of the images directory
   $response = $filesApi->delete($fileName);

   // Delete a file from the logos subdirectory of the images directory
   $filesApi->setFolder('images/logos');
   $response = $filesApi->delete($fileName);

   // Delete a file from the Asset upload directory
   $filesApi->setFolder('media');
   $response = $filesApi->delete($fileName);

.. vale off

HTTP request
============

.. vale on

``DELETE /files/DIR/FILE/delete``

Replace ``DIR`` with ``images`` or ``media``, as :ref:`Directories <files directories>` describes. Replace ``FILE`` with the filename, such as the ``name`` that :ref:`Create file <rest_api/files:Create file>` returns.

**Required permission:** none

Query parameters
----------------

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``subdir``
     - string
     - Subdirectory that holds the file, relative to ``DIR``

Response
========

* Returns ``200 OK`` when the request successfully deletes the file.
* Returns ``404 Not Found`` when the file doesn't exist in the directory.
* Returns ``406 Not Acceptable`` when ``DIR`` isn't ``images`` or ``media``, or when the subdirectory doesn't exist.
* Returns ``500 Internal Server Error`` when Mautic can't write to the file. Mautic doesn't delete the file.

.. code-block:: json

   {
       "success": true
   }

Properties
----------

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``success``
     - boolean
     - ``true`` when Mautic deleted the file. The value is also ``true`` for a subdirectory name, but Mautic doesn't delete subdirectories
