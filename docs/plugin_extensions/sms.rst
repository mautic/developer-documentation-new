SMS and MMS
###########

This document describes how to extend Mautic's SMS capabilities by building a custom transport in a Plugin. It walks through implementing the transport interfaces, adding bulk and MMS support, registering the transport, hooking into the Contact filtering pipeline, and reacting to SMS lifecycle and reply events.

.. vale off

.. note::

   Extending generally works by hooking into events using event listeners or subscribers. Read more about them in the :doc:`/plugins/event_listeners` section.

.. vale on

Transport interfaces
********************

A custom transport implements one or more interfaces from the ``Mautic\SmsBundle\Sms`` namespace, depending on the capabilities it provides. These interfaces live in Mautic core, so your Plugin implements them rather than redefining them.

* :xref:`TransportInterface source` - the base interface every transport must implement. It defines ``sendSms(Lead $lead, $content)``, which sends a single message and returns ``true`` on success or an error message string on failure.
* :xref:`BulkTransportInterface source` - extends ``TransportInterface`` to enable native batch sending through ``sendBatchSms(RecipientCollection $collection, string $content): RecipientCollection``. Transports that implement only ``TransportInterface`` fall back to iterative per-Contact sending.
* :xref:`MMSTransportInterface source` - adds MMS support with media attachments through ``sendMms(Lead $lead, string $content, array $media): bool|string``. Because of carrier restrictions, MMS currently works only for recipients in the US, Canada, and Australia.

For the authoritative method signatures and documentation blocks, see the linked source files.

Building a custom SMS transport
*******************************

.. vale off

For the general Plugin layout, see the :doc:`Plugin structure</plugins/structure>` section.

.. vale on

The worked example below builds a transport inside a Plugin named ``HelloWorldBundle``. The transport-related files sit under the bundle's ``Sms/Transport`` directory:

.. code-block:: text

   plugins/HelloWorldBundle/
   ├── Config/
   │   └── services.php
   └── Sms/
       └── Transport/
           └── HelloWorldTransport.php

Implementing the transport
==========================

Implement the interfaces for the capabilities your provider supports. The example below implements all three, so the transport handles single SMS, bulk SMS, and MMS.

.. code-block:: php

   <?php
   // plugins/HelloWorldBundle/Sms/Transport/HelloWorldTransport.php

   declare(strict_types=1);

   namespace MauticPlugin\HelloWorldBundle\Sms\Transport;

   use Mautic\LeadBundle\Entity\Lead;
   use Mautic\SmsBundle\Collection\RecipientCollection;
   use Mautic\SmsBundle\Sms\BulkTransportInterface;
   use Mautic\SmsBundle\Sms\MMSTransportInterface;
   use Mautic\SmsBundle\Sms\TransportInterface;

   class HelloWorldTransport implements TransportInterface, BulkTransportInterface, MMSTransportInterface
   {
       public function sendSms(Lead $lead, $content)
       {
           $phone = $lead->getPhone();
           if (empty($phone)) {
               return 'No phone number available';
           }

           // Send the SMS through your provider here.
           // Return true on success or an error message string on failure.
           return true;
       }

       public function sendBatchSms(RecipientCollection $collection, string $content): RecipientCollection
       {
           foreach ($collection as $recipient) {
               $lead = $recipient->getLead();

               // getFinalMessage() returns the message with tokens already
               // replaced for this recipient.
               $message = $recipient->getFinalMessage();

               $success = $this->sendToProvider($lead, $message);

               // Record the outcome so Mautic can report per-Contact results.
               $recipient->setResult($success);
           }

           return $collection;
       }

       public function sendMms(Lead $lead, string $content, array $media): bool|string
       {
           // Send the MMS with its media attachments here.
           return true;
       }
   }

Registering the transport
==========================

Register the transport as a Symfony service in your Plugin's ``Config/services.php`` and tag it ``mautic.sms_transport``. Implementing ``TransportInterface`` doesn't tag the service for you, so you must declare the tag explicitly. The ``SmsTransportPass`` compiler pass then collects every service carrying this tag.

The ``integrationAlias`` tag argument is the name of the Plugin's Integration. Mautic looks up the Integration with this name and offers the transport only when that Integration is active. If you omit the argument, Mautic uses the service ID, which doesn't match an Integration.

The Integration name is the filename of the Plugin's ``Integration/*Integration.php`` class without the ``Integration`` suffix. For example, ``Integration/HelloWorldIntegration.php`` has the name ``HelloWorld``. The SMS settings list the transport by its service ID, translated if a translation exists.

.. note::

   Mautic skips its default service loading for a Plugin that has a ``Config/services.php`` file. The Plugin needs a Dependency Injection Extension class that loads the file. See :ref:`Plugins/Autowiring:Autowiring`.

The following example loads the Plugin's namespace to keep the Plugin's other services registered, then tags the transport:

.. code-block:: php

   <?php
   // plugins/HelloWorldBundle/Config/services.php

   declare(strict_types=1);

   use Mautic\CoreBundle\DependencyInjection\MauticCoreExtension;
   use Symfony\Component\DependencyInjection\Loader\Configurator\ContainerConfigurator;

   return function (ContainerConfigurator $configurator): void {
       $services = $configurator->services()
           ->defaults()
           ->autowire()
           ->autoconfigure()
           ->public();

       $services->load('MauticPlugin\\HelloWorldBundle\\', '../')
           ->exclude('../{'.implode(',', MauticCoreExtension::DEFAULT_EXCLUDES).'}');

       $services->set(\MauticPlugin\HelloWorldBundle\Sms\Transport\HelloWorldTransport::class)
           ->tag('mautic.sms_transport', ['integrationAlias' => 'HelloWorld']);
   };

To handle delivery callbacks from your provider, register a callback handler service with the ``mautic.sms_callback_handler`` tag. Mautic's built-in :xref:`Twilio transport source` is a useful reference for a complete transport and callback implementation.

Bulk sending and recipient data
********************************

When a transport implements ``BulkTransportInterface``, Mautic passes a :xref:`RecipientCollection source` to ``sendBatchSms()``. The collection extends ``\ArrayIterator``, so you can iterate it directly, and each item is an :xref:`SmsRecipientDTO source`.

Each Data Transfer Object - DTO - wraps one Contact together with its token data. The methods most relevant to a transport are:

.. vale off

* ``getLead()`` - Returns the ``Lead`` entity for this recipient.
* ``getFinalMessage()`` - Returns the message body with tokens already replaced for this recipient.
* ``getSubstitutionData()`` - Returns the raw token values, useful for providers that perform their own substitution.
* ``setResult(bool $result)`` - Records whether the send succeeded so Mautic can report per-Contact outcomes.

.. vale on

Contact filtering events
************************

Three events fire sequentially during SMS sending to filter Contacts before dispatch. Subscribe to them to exclude Contacts based on custom criteria. Mautic dispatches each of them by its event class, so key ``getSubscribedEvents()`` on the class name.

.. vale off

To confirm Mautic registered your listener under the event's class name, run:

.. code-block:: bash

   bin/console debug:event-dispatcher 'Mautic\SmsBundle\Event\DncEvent'

Your subscriber's class and method appear in the listing for ``Mautic\SmsBundle\Event\DncEvent``. If they're absent, Mautic hasn't registered the subscriber for that event.

For how to register a subscriber, see the :doc:`listeners and subscribers</plugins/event_listeners>` section.

Do Not Contact filter
=====================

Subscribe to ``DncEvent::class`` to filter Contacts based on **Do Not Contact** status.

.. vale on

.. code-block:: php

   <?php

   declare(strict_types=1);

   use Mautic\SmsBundle\Event\DncEvent;
   use Symfony\Component\EventDispatcher\EventSubscriberInterface;

   final class SmsFilterSubscriber implements EventSubscriberInterface
   {
       public static function getSubscribedEvents(): array
       {
           return [
               DncEvent::class => ['onDncFilter', 0],
           ];
       }

       public function onDncFilter(DncEvent $event): void
       {
           foreach ($event->getContacts() as $id => $contact) {
               // shouldExclude() stands in for your own exclusion logic.
               if ($this->shouldExclude($contact)) {
                   $event->removeContact($id);
               }
           }
       }
   }

Queue filter
============

.. vale off

Subscribe to ``QueueEvent::class`` to filter Contacts based on frequency rules or queueing logic. The listener receives a ``QueueEvent``.

.. vale on

Generic filter
==============

.. vale off

Subscribe to ``FilterEvent::class`` for any remaining filtering logic, such as removing Contacts without phone numbers. The listener receives a ``FilterEvent``.

.. vale on

``DncEvent`` and ``FilterEvent`` share a common API, shown here for :xref:`FilterEvent source`:

* ``getContacts()`` - Returns the array of Contacts
* ``removeContact(int $id)`` - Remove a single Contact by ID
* ``removeContacts(array $contacts)`` - Remove multiple Contacts
* ``getRemovedContacts()`` - Get the list of removed Contacts

``QueueEvent`` also exposes ``getContacts()``, but it queues Contacts rather than removing them, so it exposes ``queueContact(int $id)``, ``queueContacts(array $contacts)``, and ``getQueuedContacts()`` instead of the ``remove*``/``getRemovedContacts()`` methods.

Campaign SMS events
*******************

When integrating SMS with Campaigns, use the batch Campaign action event for better performance.

Batch action event
==================

Use ``SmsEvents::ON_CAMPAIGN_TRIGGER_BATCH_ACTION`` to handle Campaign SMS actions. Set it as the ``batchEventName`` when registering the action on ``CampaignBuilderEvent::class``. See :doc:`/plugin_extensions/campaigns` for the full Campaign action workflow.

.. code-block:: php

   <?php

   use Mautic\CampaignBundle\Event\CampaignBuilderEvent;
   use Mautic\SmsBundle\SmsEvents;

   public function onCampaignBuild(CampaignBuilderEvent $event): void
   {
       $event->addAction(
           'my_plugin.send_sms',
           [
               'label'          => 'Send Custom SMS',
               'batchEventName' => SmsEvents::ON_CAMPAIGN_TRIGGER_BATCH_ACTION,
               // Other configuration...
           ]
       );
   }

SMS lifecycle and reply events
******************************

Subscribe to these events to run custom logic when a User saves or deletes an SMS, or when a Contact replies to one. Mautic dispatches each of them by its event class, so key ``getSubscribedEvents()`` on the class name. For SMS saves and deletes, Mautic dispatches the generic entity events from the ``Mautic\CoreBundle\Event`` namespace. ``ReplyEvent`` lives in the ``Mautic\SmsBundle\Event`` namespace.

.. vale off

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Event class
     - Fires
   * - ``EntityPreSave``
     - Before Mautic saves an SMS.
   * - ``EntityPostSave``
     - After Mautic saves an SMS.
   * - ``EntityPreDelete``
     - Before Mautic deletes an SMS.
   * - ``EntityPostDelete``
     - After Mautic deletes an SMS.
   * - ``ReplyEvent``
     - When Mautic receives an SMS reply from a Contact.

.. vale on

Mautic dispatches the four generic entity events when it saves or deletes other entities too, so return early when ``getEntity()`` doesn't return a ``Mautic\SmsBundle\Entity\Sms``. Use ``isNew()`` to tell whether the save created the SMS. ``ReplyEvent`` exposes the Contact through ``getContact()`` and the reply text through ``getMessage()``.

.. code-block:: php

   <?php

   declare(strict_types=1);

   use Mautic\CoreBundle\Event\EntityPostSave;
   use Mautic\SmsBundle\Entity\Sms;
   use Mautic\SmsBundle\Event\ReplyEvent;
   use Symfony\Component\EventDispatcher\EventSubscriberInterface;

   final class SmsLifecycleSubscriber implements EventSubscriberInterface
   {
       public static function getSubscribedEvents(): array
       {
           return [
               EntityPostSave::class => ['onEntityPostSave', 0],
               ReplyEvent::class     => ['onSmsReply', 0],
           ];
       }

       public function onEntityPostSave(EntityPostSave $event): void
       {
           $sms = $event->getEntity();
           if (!$sms instanceof Sms) {
               return;
           }

           // Sync $sms to an external system, for example.
       }

       public function onSmsReply(ReplyEvent $event): void
       {
           $contact = $event->getContact();
           $message = $event->getMessage();
           // Handle the reply, for example by forwarding it to a support tool.
       }
   }

SMS event constants
*******************

The :xref:`SmsEvents source` class defines these string-keyed SMS event constants:

.. vale off

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Event constant
     - Description
   * - ``TOKEN_REPLACEMENT``
     - Fires right before Mautic returns SMS content, so listeners can replace tokens. The listener receives a ``Mautic\CoreBundle\Event\TokenReplacementEvent``.
   * - ``SMS_ON_SEND``
     - Registers the Webhook event type for sent SMS messages.
   * - ``ON_CAMPAIGN_TRIGGER_BATCH_ACTION``
     - Fires when a Campaign triggers an SMS action for a batch of Contacts.
   * - ``ON_CAMPAIGN_REPLY``
     - Identifies the Campaign decision that fires when a Contact replies to an SMS. The listener receives a ``ReplyEvent``.

.. vale on

To filter Contacts, subscribe to the event classes in `Contact filtering events`_.
