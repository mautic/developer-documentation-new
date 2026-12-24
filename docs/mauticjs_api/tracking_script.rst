Tracking script ``MauticJS (mtc.js)``
#####################################

Mautic provides a means for Plugins to inject custom JavaScript into ``mtc.js``, the PHP generated script that manages Mautic's tracking pixel and Dynamic Web Content.
You can embed ``mtc.js`` in third party websites to manage communication between those and Mautic.

.. note:: For basic guidance on how to implement ``mtc.js`` on your website, please visit the :xref:`Mautic User Documentation<Mautic tracking script docs>`.

``mtc.js``
**********

.. code-block:: php

   <?php

   namespace Mautic\PageBundle\EventListener;

   use Mautic\CoreBundle\Event\BuildJsEvent;
   use Mautic\PageBundle\Event\TrackingEvent;
   use Symfony\Component\EventDispatcher\EventSubscriberInterface;

   class TrackingSubscriber implements EventSubscriberInterface
   {
       public static function getSubscribedEvents()
       {
           return [
               BuildJsEvent::class  => ['onBuildJs', 0],
               TrackingEvent::class => ['onContactTracked', 0],
           ];
       }

       public function onBuildJs(BuildJsEvent $event)
       {
           $event->appendJs(
               <<<JS

           document.addEventListener('mauticPageEventDelivered', function(e) {
               var detail   = e.detail;
               if (detail.response && detail.response.events && detail.response.events.tracked) {
                   console.log(detail.response.events.tracked);
               }
         });

   JS
           );
       }

       public function onContactTracked(TrackingEvent $event)
       {
           $contact  = $event->getContact();
           $response = $event->getResponse();

           $response->set(
               'tracked',
               [
                   'email' => $contact->getEmail()
               ]
           );
       }
   }

To inject custom JavaScript into ``mtc.js``, use an :ref:`Event Listener <event listeners>` for the ``BuildJsEvent`` event.
This event receives a ``Mautic\CoreBundle\Event\BuildJsEvent`` object. Call ``$event->appendJs($js, $sectionName);`` on it to inject the script's code.

.. note::

   Since Mautic 8, ``BuildJsEvent`` and ``TrackingEvent`` dispatch by class rather than by the ``CoreEvents`` and ``PageEvents`` constants - see :ref:`Mautic 8 class-name event dispatch <Mautic 8 class-name event dispatch>` for what breaks if you don't re-key.

.. note::

   ``appendJs()`` still works but now delegates to ``appendJsForScope()`` with ``BuildJsScope::TRACKING``, so Mautic treats code appended this way as ``TRACKING`` scope and includes it only in tracking-enabled builds - including ``/mtc.js`` and ``/mautic-tracking.js`` - but excludes it from ``/mautic-essential.js``. See :ref:`Script scopes and split scripts<mauticjs_api/tracking_script:Script scopes and split scripts>`.

.. warning:: Note that the code that triggers the tracking call to Mautic has a priority of -255. Thus, any listener to this event should use a priority greater than -255.

.. warning:: Only use native JavaScript or <a href="#mauticjs-api-functions">MauticJS API functions</a> since ``jQuery`` and other libraries aren't guaranteed to be available in third party websites.


.. vale off

Script scopes and split scripts
*******************************

.. vale on

Mautic generates its JavaScript under a scope model defined by ``Mautic\CoreBundle\Event\BuildJsScope``, an ``enum`` with three cases:

* ``RUNTIME`` - the anonymous bootstrap runtime that the other scopes depend on. It performs no tracking.
* ``ESSENTIAL`` - pre-consent features that need no identity, such as preserving existing Dynamic Content fallback content without making a new request, and initializing Forms already embedded in that fallback content.
* ``TRACKING`` - the identity and tracking code, including the tracking pixel and the ``/mtc/event`` call.

When you key your subscriber on ``BuildJsEvent::class``, the ``BuildJsEvent`` object exposes which scopes the current build accepts. Its constructor accepts an ``array $acceptedScopes`` that defaults to all three cases - ``[BuildJsScope::RUNTIME, BuildJsScope::ESSENTIAL, BuildJsScope::TRACKING]`` - so a single subscriber can contribute code to more than one generated script depending on the scope it targets.

.. warning::

   A subscriber that only calls the legacy ``appendJs()`` now contributes ``TRACKING`` scoped code and is therefore excluded from ``/mautic-essential.js``. If a Plugin's code must run in the essential, pre-consent context, the subscriber must call ``appendJsForScope()`` with ``BuildJsScope::ESSENTIAL``. It can also gate on ``acceptsScope()`` first to skip building a payload the build would discard.

   Mind the argument positions when migrating: the legacy ``appendJs($js, $section)`` takes the section name as the second argument, whereas ``appendJsForScope($js, BuildJsScope $scope, $section = '')`` inserts the scope as the second argument and moves the section name to the third. A mechanical find-and-replace that keeps the old argument order would pass the section string where the scope now goes.

.. vale off

``appendJsForScope($js, BuildJsScope $scope, $section = '')``
=============================================================

.. vale on

Appends code for a specific scope. If the current build doesn't accept that scope, the call is a no-op and returns the event without appending anything. Use it when a Plugin needs to inject code into the essential, pre-consent build rather than the tracking layer.

.. code-block:: php

   <?php

   namespace MauticPlugin\HelloWorldBundle\EventListener;

   use Mautic\CoreBundle\Event\BuildJsEvent;
   use Mautic\CoreBundle\Event\BuildJsScope;
   use Symfony\Component\EventDispatcher\EventSubscriberInterface;

   class EssentialSubscriber implements EventSubscriberInterface
   {
       public static function getSubscribedEvents()
       {
           return [
               BuildJsEvent::class => ['onBuildJs', 0],
           ];
       }

       public function onBuildJs(BuildJsEvent $event)
       {
           $event->appendJsForScope(
               <<<JS

           MauticJS.log('essential runtime loaded');

   JS,
               BuildJsScope::ESSENTIAL,
               'essentialGreeting'
           );
       }
   }

.. vale off

``acceptsScope(BuildJsScope $scope): bool``
===========================================

.. vale on

Reports whether the current build accepts a given scope. Call it to return early from a subscriber when the build doesn't include the scope you target, so you avoid building a payload that Mautic would discard.

.. code-block:: php

   <?php

   namespace MauticPlugin\HelloWorldBundle\EventListener;

   use Mautic\CoreBundle\Event\BuildJsEvent;
   use Mautic\CoreBundle\Event\BuildJsScope;
   use Symfony\Component\EventDispatcher\EventSubscriberInterface;

   class TrackingLoggerSubscriber implements EventSubscriberInterface
   {
       public static function getSubscribedEvents()
       {
           return [
               BuildJsEvent::class => ['onBuildJs', 0],
           ];
       }

       public function onBuildJs(BuildJsEvent $event)
       {
           if (!$event->acceptsScope(BuildJsScope::TRACKING)) {
               return;
           }

           $event->appendJsForScope(
               <<<JS

           document.addEventListener('mauticPageEventDelivered', function (e) {
               MauticJS.log(e.detail);
           });

   JS,
               BuildJsScope::TRACKING,
               'trackingLogger'
           );
       }
   }

.. vale off

Generated scripts and endpoints
*******************************

.. vale on

Mautic serves the scopes through separate endpoints so that a site can load only the code it needs before consent, then add the tracking layer later. Each endpoint path resolves against your Mautic instance's base URL.

.. list-table::
   :header-rows: 1

   * - Endpoint
     - Included scopes
     - Purpose
   * - ``/mautic-essential.js``
     - ``RUNTIME`` and ``ESSENTIAL``
     - Anonymous runtime, Dynamic Content fallback handling, and initializing Forms already embedded in fallback content. No tracking.
   * - ``/mautic-tracking.js``
     - ``TRACKING``
     - The identity and tracking layer.
   * - ``/mtc.js``
     - ``RUNTIME``, ``ESSENTIAL``, and ``TRACKING``
     - The legacy aggregate script. Unchanged.

.. vale off

Client-side runtime globals
***************************

.. vale on

The split scripts expose a small set of client-side global variables and an event so that code can detect which layers have loaded:

* ``MauticJS.runtimeReady`` - set to ``true`` once the runtime bootstrap has loaded. Tracking code guards on it before running.
* ``MauticJS.trackingEnabled`` - ``false`` in the essential or runtime build and ``true`` once the tracking layer loads. ``MauticJS.withdrawTrackingConsent()`` sets it back to ``false``.
* ``MauticJS.requestWithCredentials`` - ``false`` by default in the essential or runtime build and ``true`` once tracking loads.
* ``mauticEssentialReady`` - a convention event, not something the generated runtime emits on its own. The authoritative readiness flag is ``MauticJS.runtimeReady``. The consent-managed essential loader snippet - the copy-paste snippet that loads ``/mautic-essential.js`` - dispatches ``mauticEssentialReady`` once ``MauticJS.runtimeReady === true`` by calling ``MauticJS.dispatchEvent('mauticEssentialReady')``. That helper builds a native ``CustomEvent`` and dispatches it on ``document``, so browser-side code following the split-script loader pattern can rely on it as a readiness hook and listen with ``document.addEventListener('mauticEssentialReady', ...)``.

Because the essential script may have finished loading before your code runs - in which case the event has already fired and a late listener would never run - guard on ``MauticJS.runtimeReady`` first and run immediately when it's already ``true``, falling back to the listener only when the runtime isn't ready yet. The shipped tracking add-on snippet follows this same dual path. This handles both cases safely:

.. code-block:: js

   if (window.MauticJS && MauticJS.runtimeReady === true) {
       // essential runtime is already ready - run now
       MauticJS.log('runtime ready');
   } else {
       document.addEventListener('mauticEssentialReady', function () {
           // essential runtime is now ready - run here
           MauticJS.log('runtime ready');
       });
   }

The ``mauticEssentialReady`` event comes only from the shipped consent-managed loader snippet, not from ``/mautic-essential.js`` itself. If you use a custom loader instead, run your code from your own script tag's ``load`` or ``onload`` callback once ``MauticJS.runtimeReady === true``, or dispatch an equivalent event yourself.


Hooking into the tracking process and returning custom responses
****************************************************************


If you need to do something during the request to track the Contact through ``/mtc/event``, or append to the payload returned to the tracking code, which you can use from custom JavaScript injected through ``BuildJsEvent``, subscribe to the ``TrackingEvent`` event.
The listener can inject a custom payload through the ``Mautic\PageBundle\Event\TrackingEvent::set`` method.
This exposes the payload to the tracking code's ``mauticPageEventDelivered`` event in the ``detail.response.events`` object. See the PHP code example.

.. note::

   Since Mautic 8, ``TrackingEvent`` dispatches by class rather than the ``PageEvents::ON_CONTACT_TRACKED`` constant - see :ref:`Mautic 8 class-name event dispatch <Mautic 8 class-name event dispatch>` for what breaks if you don't re-key.

.. vale off

JavaScript Form processing hooks
********************************

.. vale on

.. code-block:: js

   if (typeof MauticFormCallback == 'undefined') {
       var MauticFormCallback = {};
   }
   MauticFormCallback['replaceWithFormName'] = {
       onValidateEnd: function (formValid) {
            // before Form submit
       },
       onResponse: function (response) { 
            // after Form submit
       }
   };

If you wish to run additional code before or after submission of the Form, create a ``MauticFormCallback`` object.
In the example code, replace ``replaceWithFormName`` with the name of your Form. 

``onValidateEnd`` and ``onResponse`` are actions called by ``Form.customCallbackHandler``. 

``onValidate()``
================

Called before built-in Form validation.
Implement this callback to override the built-in Form validation logic.

Your callback's return value determines the processing of the Form:

1. Return ``True`` to skip the built-in Form validation and **continue** with Form processing.
2. Return ``False`` to skip the built-in Form validation and **prevent** the Form submission.
3. Return ``null`` to execute built-in Form validation and let its logic determine whether to continue with or prevent the Form submission.

Returning ``True`` or ``False`` skips the execution of `onValidateStart`.

.. code-block:: js

   MauticFormCallback['replaceWithFormName'] = {
       onValidate: function () {
           // executed before built-in Form validation
           var formIsGood = True;
           var dontUpdate = False;
           if(dontUpdate){
               return null;
           }else if(formIsGood){
               return True;
           }else if(!formIsGood){
               return False;
           }
       },
   };

``onValidateStart()``
=====================

Called at the beginning of the default Form validation, this receives no values and a return value isn't required and isn't processed.

.. warning:: `onValidateStart` isn't executed if you add the ``onValidate`` callback and it returns ``True`` or ``False``.

.. code-block:: js

   MauticFormCallback['replaceWithFormName'] = {
       onValidateStart: function () {
            // executed before built-in Form validation
       },
   };

``onValidateEnd(formValid)``
============================

Called after all Form validations are complete - either the default validations and/or the ``onValidate`` callback - and before submitting the Form.
Receives ``formValid`` to determine if the Form is valid.

If this callback returns ``False`` then this prevents submitting the Form.

.. code-block:: js

   MauticFormCallback['replaceWithFormName'] = {
       onValidateEnd: function (formValid) {
            // before Form submit
            // return False; // prevents submitting the Form
       },
   };

``onErrorMark(callbackData)``
=============================

Called during error marking. It receives a ``callbackData`` object. Return ``True`` to skip the default error marking.

.. code-block:: js

   var callbackData = {
       containerId: containerId,
       valid: valid,
       validationMessage: callbackValidationMessage
   };

   MauticFormCallback['replaceWithFormName'] = {
       onErrorMark: function (callbackData) {
            // called during error marking
       },
   };

``onErrorClear(containerId)``
=============================

Called to clear an existing error. Receives ``containerId`` with the id of the element containing the error. Return ``True`` to skip the default error clearing.

.. code-block:: js

   MauticFormCallback['replaceWithFormName'] = {
       onErrorClear: function (containerId) {
            // called to clear an existing error
       },
   };

``onResponse(response)``
========================

Called prior to default Form submission response processing. Receives ``response`` containing the Form submission response.
Return ``True`` to skip the default Form submission response processing.

.. code-block:: js

   MauticFormCallback['replaceWithFormName'] = {
       onResponse: function (response) {
            // called to process the response to the Form submission
       },
   };

``onResponseStart(response)``
=============================

Called at the beginning of the default Form submission response processing. Receives ``response`` containing the Form submission response.
Return value isn't required and isn't processed.

.. warning:: onResponseStart may not get executed if the default response processing gets handled during the ``onResponse`` callback

.. code-block:: js

   MauticFormCallback['replaceWithFormName'] = {
       onResponseStart: function (response) {
            // called to process the response to the Form submission
       },
   };

``onResponseEnd(response)``
===========================

.. code-block:: js

   MauticFormCallback['replaceWithFormName'] = {
       onResponseEnd: function (response) {
            // called to process the response to the Form submission
       },
   };

Called at the end of the default Form submission response processing. Receives ``response`` containing the Form submission response.
Return value isn't required and isn't processed.

.. warning:: onResponseEnd may not get executed if the default response processing gets handled during the ``onResponse`` callback


``onMessageSet(messageObject)``
===============================

Called prior to default message insertion. Receives a ``messageObject`` containing the message and message type.
Return ``True`` to skip the default message insertion.

.. code-block:: js

   var messageObject = {
       message: message,
       type: type
   };

   MauticFormCallback['replaceWithFormName'] = {
       onErrorMark: function (messageObject) {
            // called prior to default message insertion
       },
   };

``onSubmitButtonDisable(messageObject)``
========================================

Called prior to default disabling of the submit button. Receives no values. Return ``True`` to skip the default disabling of the submit button.

.. code-block:: js

   MauticFormCallback['replaceWithFormName'] = {
       onErrorMark: function (messageObject) {
            // called prior to default message insertion
       },
   };

``onSubmitButtonEnable()``
==========================

Called prior to default enabling of the submit button. Receives no values. Return ``True`` to skip the default enabling of the submit button.

.. code-block:: js

   MauticFormCallback['replaceWithFormName'] = {
       onErrorMark: function (messageObject) {
            // called prior to default message insertion
       },
   };

``onShowNextPage()``
====================

.. vale off

Called prior to going to the next page in the Form. Useful to adjust the DOM prior to making the page visible.

.. vale on

.. code-block:: js

   MauticFormCallback['replaceWithFormName'] = {
       onShowNextPage: function (pageNumber) {
            // called prior to going to the next page
       },
   };

``onShowPreviousPage()``
========================

.. vale off

Called prior to going back to a previous page in the Form. Useful to adjust the DOM prior to making the page visible.

.. vale on

.. code-block:: js

   MauticFormCallback['replaceWithFormName'] = {
       onShowPreviousPage: function (pageNumber) {
            // called prior to going back to previous page
       },
   };

.. vale off

MauticJS API functions
**********************

.. vale on

``MauticJS.serialize(object)``
==============================

This method transforms an object properties into a key=value string, concatenating them with an ampersand.
It's used when submitting data via ``MauticJS.makeCORSRequest``.

.. code-block:: js

   var obj = {firstname: "John", lastname: "Doe"};

   var serialized = MauticJS.serialize(obj);

   alert(serialized); // Shows "firstname=John&lastname=Doe"

``MauticJS.documentReady(functionName|function)``
=================================================

This method validates if the document has finished rendering, then executes the given function.
The function argument can be the name of a function or an anonymous function.

.. code-block:: js

   function test() {
       alert('test');
   }

   MauticJS.documentReady(test);

``MauticJS.iterateCollection(collection)(functionName|function)``
=================================================================

This method iterates over the provided collection, which can be an ``array``, ``object``, ``HTMLCollection``, etc. - it uses the provided function argument.
The function argument can be the name of a function or an anonymous function. The function receives the collection node and the iteration number as arguments.

.. code-block:: js

   var videos = document.getElementsByTagName('video');

   // Add a custom data attribute to all videos
   MauticJS.iterateCollection(videos)(function(node, i) {
       node.dataset.customAttribute = 'test';
   });

``MauticJS.log(arguments)``
===========================

This method is a lightweight wrapper around ``console.log``. It exists because some browsers don't provide this feature.
It takes any number of arguments, logs them, then passes those same arguments to the ``console.log`` method if it exists.

.. code-block:: js

   MauticJS.log('Something happened');

``MauticJS.createCORSRequest(method, url)``
===========================================

This method creates an ``XMLHttpRequest``, then checks to see if it supports the ``withCredentials`` property.
If not, the User is probably on Windows, so it then checks for the existence of ``XDomainRequest``, then creates it if found.
Finally, it opens then returns the ``XHR``. You can use that to send cross-domain requests that include the cookies for the domain.
It's used internally within the ``MauticJS.makeCORSRequest`` method.

.. code-block:: js

   MauticJS.createCORSRequest('GET', 'https://mymautic.com/dwc/slot1');

``MauticJS.makeCORSRequest(method, url, data, callbackSuccess, callbackError)``
===============================================================================

This method uses ``MauticJS.createCORSRequest`` to open a cross domain request to the specified URL, then sets the ``callbackSuccess`` and ``callbackError`` values accordingly.
You may omit either of the callbacks. If you do, the callbacks get replaced with a basic function that uses ``MauticJS.log(response)`` to log the response from the request.
The callback methods receive the server response and the ``XHR`` object as arguments.
If the response is a JSON string, it's automatically parsed to a JSON object.
The data argument gets serialized using ``MauticJS.serialize(data)``, then sent with the request to the server.
All requests made this way have the ``X-Requested-With`` header set to ``XMLHttpRequest``.

.. code-block:: js

   MauticJS.makeCORSRequest('GET', 'https://mymautic.com/dwc/slot1', [], function (response, xhr) {
       if (response.success) {
           document.getElementById('slot1').innerHTML = response.content;
       }
   });

``MauticJS.parseTextToJSON(maybeJSON)``
=======================================

This method takes a text string and verifies whether it's a valid JSON string. If so, it parses it into a JSON object and returns.
If not, then it simply returns the argument passed to it.

.. code-block:: js

   var text = '{"firstname": "John", "lastname": "Doe"}';

   var json = MauticJS.parseTextToJSON(text);

   alert(json); // Will show [object Object]

   var text = 'not valid json';

   var json = MauticJS.parseTextToJSON(text);

   alert(json); // Will show 'not valid json'

``MauticJS.withdrawTrackingConsent(callback)``
==============================================

Call this method from a consent manager when a visitor withdraws tracking consent. It's part of the ``TRACKING`` scope, so ``/mtc.js`` and ``/mautic-tracking.js`` include it, but ``/mautic-essential.js`` doesn't.

The method takes these steps:

#. Sets ``MauticJS.trackingEnabled`` to ``false``, so the webpage sends no more tracking requests, such as the ``mt('send', 'pageview')`` requests to ``/mtc/event``. The tracking script also stops reading identifiers from local storage and stops adding them to requests.
#. Removes ``mtc_id`` from the website's cookies and local storage. The withdrawal doesn't send it.
#. Waits for page events that are still on their way, for up to 10 seconds. This covers requests to ``/mtc/event``, the tracking image that the script loads when such a request fails, and the ``GET /mtc`` request that looks up the Contact after the tracking image loads. Mautic's answer to each of these sets its ``mautic_device_id`` cookie again, so the withdrawal goes out after it and Mautic forgets that device too. The tracking script doesn't store the IDs from that answer on the website. After 10 seconds, the method aborts the requests that are still on their way and stops the tracking image from loading. A late answer then can't set the cookie again.
#. Sends a ``POST`` request to ``/mtc/withdraw`` with the device IDs that the website's ``mautic_device_id`` cookie and local storage hold.
#. After Mautic responds with ``{"success": 1}``, removes ``mautic_device_id`` from the website's cookies and local storage.
#. If the request fails, sends the withdrawal again with ``navigator.sendBeacon()``. That request needs no CORS answer, and the browser sends Mautic's cookies with it, so Mautic acts on it. The script can't read Mautic's response to it. When ``navigator.sendBeacon()`` returns ``true``, the browser delivers the request even after the page closes, so the script also removes ``mautic_device_id`` from the website.

Mautic might already have processed a request that the method aborts after 10 seconds. Mautic then keeps the device ID that its answer to that request carries. The browser never receives that ID, so the withdrawal can't send it, and the ID doesn't identify the browser.

The optional ``callback`` receives two arguments:

* ``success`` - ``true`` when Mautic responds with ``{"success": 1}``. ``false`` when the request fails or Mautic responds with anything else.
* ``sent`` - ``true`` when ``success`` is ``false`` but the script sent the withdrawal with ``navigator.sendBeacon()``. Mautic acts on that request but can't confirm it.

The device IDs stay on the website only when the script couldn't send the withdrawal at all. After ``false`` and ``false``, you can call the method again.

The visitor might leave the page, with a ``pagehide`` event, before Mautic answers or while the method still waits for page events or the Contact lookup. The method then sends the withdrawal with ``navigator.sendBeacon()`` straight away. It removes ``mautic_device_id`` when the browser accepts that request. The callback doesn't run in that case.

The website might be on a different domain than Mautic, with **Restrict Domains** set to **Yes** in Mautic's CORS settings. Then add the website's domain to **Valid Domains**, as for tracking requests to ``/mtc/event``. Otherwise, the browser blocks Mautic's answer to ``/mtc/withdraw``. The callback then receives ``false`` and ``true``. Mautic acts on the ``navigator.sendBeacon()`` request, and the script removes ``mautic_device_id`` from the website.

.. code-block:: js

   MauticJS.withdrawTrackingConsent(function (success, sent) {
       if (success) {
           MauticJS.log('Mautic forgot this browser');
       } else if (sent) {
           MauticJS.log('Withdrawal sent, but Mautic could not confirm it');
       } else {
           MauticJS.log('Withdrawal request failed');
       }
   });

When the tracking script isn't loaded, a consent manager can send the ``POST /mtc/withdraw`` request itself, with credentials so that the browser includes Mautic's cookies. Mautic takes the device IDs from its ``mautic_device_id`` cookie and from an optional ``mautic_device_id`` request parameter, which can hold two device IDs separated by commas. Mautic ignores any device IDs after the first two. It also ignores any value that can't be a device ID. A device ID holds only letters and digits, up to 191 characters. For each device ID, Mautic removes the tracking ID from the matching device, so that ID no longer identifies the Contact. Mautic doesn't change the Contact's other devices, and it never looks up a device by Contact ID. Mautic keeps one device per Contact for each combination of device type, brand, model, and operating system. Two browsers on the same device can therefore share a device ID. In that case, the other browser's device ID also stops identifying the Contact. Mautic also expires its ``mautic_device_id``, ``mtc_id``, ``mautic_referer_id``, and ``mautic_session_id`` cookies, then responds with ``{"success": 1}``. If a User has logged in to Mautic in that browser, Mautic changes nothing and responds with ``{"success": 0}``. The endpoint accepts only ``POST`` requests. It takes no token and accepts requests from any origin. That way, a consent manager on any website can reach it, also with a plain ``POST`` that needs no CORS answer. Another website can only use it to make the browser anonymous to Mautic again.

The endpoint only expires cookies on Mautic's domain. If a consent manager calls it directly, the consent manager also removes ``mtc_id`` and ``mautic_device_id`` from the website's cookies and local storage.

Withdrawal only removes the link between the browser's device IDs and the Contact. Mautic doesn't delete or change the Contact, and it doesn't record the withdrawal. The Contact's recorded activity stays until the website deletes the Contact or removes that data. This includes its hits, which still hold the old device ID, its IP addresses, Form submissions, and Asset downloads.

Withdrawal stops tracking only on the current webpage. Neither Mautic nor the tracking script stores the visitor's choice. The visitor might reload the webpage or open another one that loads ``/mtc.js`` or ``/mautic-tracking.js``. The script then tracks the browser again with a new device ID. To keep tracking off, the consent manager stores the visitor's choice and doesn't load the tracking script again until the visitor consents again.

The consent manager can only keep tracking off on website pages where it controls whether the tracking script loads. That doesn't cover Mautic Landing Pages or tracked links, which Mautic tracks on the server:

* Mautic records every Landing Page view on the server, and Landing Pages load ``/mtc.js`` themselves. If the visitor opens or reloads a Landing Page after withdrawing consent, Mautic tracks the browser again, whatever the consent manager does.
* Mautic records clicks on tracked links on the server.

The ``track_contact_by_ip`` setting is **Identify visitors by IP** in the tracking settings. When it's on, Mautic can link the browser's next request from the same IP address back to the old Contact.

``MauticJS.insertScript(scriptUrl)``
====================================

This method inserts a script tag with the provided URL in the head of your document, before other scripts.

.. code-block:: js

   MauticJS.insertScript('http://google.com/ga.js');
