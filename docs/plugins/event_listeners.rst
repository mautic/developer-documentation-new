.. note::

   The content for this page requires a major update. The legacy page contains outdated and potentially inaccurate information. You can still access it in the :xref:`legacy repository`.

   If you're interested in helping develop the new content for this page and others, consider joining the documentation efforts.

   Please read the :xref:`dev docs contributing guidelines` and :xref:`Contributing to Mautic’s documentation` to get started.

.. vale on

.. _event listeners:

Event listeners
###############

.. vale off

Mautic leverages Symfony's EventDispatcher to execute and communicate various actions through Mautic. Plugins can hook into these to extend Mautic's capabilities. For examples, see the Plugin Extensions pages, such as :doc:`/plugin_extensions/campaigns` and :doc:`/plugin_extensions/forms`.

.. vale on

.. code-block:: php

    <?php
    // plugins/HelloWorldBundle/EventListener/LeadSubscriber.php

    declare(strict_types=1);

    namespace MauticPlugin\HelloWorldBundle\EventListener;

    use Mautic\CoreBundle\Event\EntityPostDelete;
    use Mautic\CoreBundle\Event\EntityPostSave;
    use Mautic\LeadBundle\Entity\Lead;
    use Symfony\Component\EventDispatcher\EventSubscriberInterface;

    final class LeadSubscriber implements EventSubscriberInterface
    {
        public static function getSubscribedEvents(): array
        {
            return [
                EntityPostSave::class   => ['onLeadPostSave', 0],
                EntityPostDelete::class => ['onLeadDelete', 0],
            ];
        }

        public function onLeadPostSave(EntityPostSave $event): void
        {
            $lead = $event->getEntity();
            if (!$lead instanceof Lead) {
                return;
            }

            // do something
        }

        public function onLeadDelete(EntityPostDelete $event): void
        {
            $lead = $event->getEntity();
            if (!$lead instanceof Lead) {
                return;
            }

            $deletedId = $lead->deletedId;

            // do something
        }
    }

Event subscribers
*****************

The easiest way to listen to various events is to use an event subscriber. Read more about :xref:`Symfony event subscribers` in Symfony's documentation.

A Plugin event subscriber implements ``Symfony\Component\EventDispatcher\EventSubscriberInterface`` and returns the events it listens to from ``getSubscribedEvents()``, as the earlier ``LeadSubscriber`` example does. When the Plugin's ``Config/services.php`` file turns on autoconfiguration for its services, Symfony registers the subscriber without a separate service definition. See :ref:`Plugins/Autowiring:Autowiring`.

Attribute listeners
*******************

Instead of implementing ``Symfony\Component\EventDispatcher\EventSubscriberInterface``, you can mark each listener method with Symfony's ``#[AsEventListener]`` attribute. Most of Mautic's own listeners and the Plugins bundled with Mautic use this attribute for Symfony events. Symfony only registers attribute listeners on autoconfigured services, so the Plugin's ``Config/services.php`` file must call ``->autoconfigure()``.

.. code-block:: php

    <?php
    // plugins/HelloWorldBundle/EventListener/LeadListener.php

    declare(strict_types=1);

    namespace MauticPlugin\HelloWorldBundle\EventListener;

    use Mautic\CoreBundle\Event\EntityPostSave;
    use Mautic\LeadBundle\Entity\Lead;
    use Symfony\Component\EventDispatcher\Attribute\AsEventListener;

    final class LeadListener
    {
        #[AsEventListener(event: EntityPostSave::class)]
        public function onLeadPostSave(EntityPostSave $event): void
        {
            $lead = $event->getEntity();
            if (!$lead instanceof Lead) {
                return;
            }

            // do something
        }
    }

The ``event`` argument takes the event class. The optional ``priority`` argument sets the order, and listeners with a higher priority run first. When your listener must run before or after a Mautic listener for the same event, set an explicit ``priority`` rather than relying on registration order.

Some Mautic base classes, such as ``Mautic\CoreBundle\EventListener\CommonStatsSubscriber``, declare their listener methods with ``#[AsEventListener]``. A class that extends one of them inherits those listeners, provided the class's service has autoconfiguration turned on. PHP doesn't copy attributes to an overriding method, so if you override a listener method such as ``onStatsFetch()``, add ``#[AsEventListener]`` to the override. Otherwise, Symfony doesn't register it.

By default, the attribute registers the listener with Symfony's main event dispatcher. To listen on another dispatcher service, pass its service ID in the optional ``dispatcher`` argument. For example, ``#[AsEventListener(event: LoginSuccessEvent::class, dispatcher: 'security.event_dispatcher.main')]`` only receives login events from Mautic's ``main`` firewall. Some subscribers don't use a dispatcher service, so they keep their own registration:

* A Symfony Form event subscriber, such as ``Mautic\CoreBundle\Form\EventListener\CleanFormSubscriber``, still implements ``Symfony\Component\EventDispatcher\EventSubscriberInterface``. Each Form has its own event dispatcher, so the Form type adds the subscriber with ``$builder->addEventSubscriber()``.
* A ``POST_SERIALIZE`` event subscriber still implements ``JMS\Serializer\EventDispatcher\EventSubscriberInterface``.

Available events
****************

There are many events available throughout Mautic. To discover which events Mautic dispatches, run ``bin/console debug:event-dispatcher``. With no argument, it lists every event alongside its registered listeners. Pass an event name, or a partial name, to filter the output to matching events.

.. _mautic 8 class-name event dispatch:

Subscribing by event class
==========================

Mautic dispatches most events by the event object alone, following the Symfony convention that an event's class name is its event name. Key ``getSubscribedEvents()`` on ``EventClass::class``, as the earlier ``LeadSubscriber`` example does.

A subscriber keyed on a name that Mautic doesn't dispatch under receives nothing, and Mautic doesn't raise an error or write a log entry. Some ``*Events`` classes define a constant for an event that Mautic dispatches by class, for example ``StageEvents::STAGE_ON_BUILD`` for ``StageBuilderEvent``. Key subscribers for these events on the event class, not on the constant.

Mautic dispatches the events that a bundle or Plugin names when it registers a Campaign action, condition, or decision, a Form submit action or Form Field validation, or a Point Trigger event under a string event name. Mautic dispatches these events under the ``eventName`` or ``batchEventName`` value from the registration, so key their subscribers on that value.

To list the listeners registered for an event, run ``bin/console debug:event-dispatcher`` with the event class:

.. code-block:: console

    bin/console debug:event-dispatcher "Mautic\FormBundle\Event\SubmissionEvent"

The output lists every listener registered under that name, even when Mautic doesn't dispatch the event under it. To confirm the name that Mautic dispatches an event under, find the event's ``dispatch()`` call in the Mautic source code.

.. vale off

AssetBundle events
==================

.. vale on

Mautic dispatches the following AssetBundle events by event class. The classes live in the ``Mautic\AssetBundle\Event`` namespace:

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Event class
     - Description
   * - ``AssetLoadEvent``
     - Dispatched when Mautic records an Asset download.
   * - ``RemoteAssetBrowseEvent``
     - Dispatched when Mautic lists the files of a remote storage Integration.

To react when Mautic saves or deletes an Asset, subscribe to the generic ``EntityPreSave``, ``EntityPostSave``, ``EntityPreDelete``, and ``EntityPostDelete`` events described in :ref:`Entity save and delete events <entity save and delete events>`. Return early when ``getEntity()`` doesn't return a ``Mautic\AssetBundle\Entity\Asset``.

.. vale off

DashboardBundle events
======================

.. vale on

Mautic dispatches the following DashboardBundle events by event class. The classes live in the ``Mautic\DashboardBundle\Event`` namespace:

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Event class
     - Description
   * - ``WidgetTypeListEvent``
     - Dispatched when Mautic builds the list of available Widget types.
   * - ``WidgetFormEvent``
     - Dispatched when Mautic builds the configuration fields for a Widget type.
   * - ``PreLoadWidgetDetailEvent``
     - Dispatched when Mautic renders a Widget preview without data.
   * - ``GenerateWidgetDetailEvent``
     - Dispatched when Mautic loads the content of a Widget with its data.

``PreLoadWidgetDetailEvent`` and ``GenerateWidgetDetailEvent`` extend the abstract ``WidgetDetailEvent``, so a listener method can type-hint ``WidgetDetailEvent``, as in this partial subscriber:

.. code-block:: php

    <?php

    use Mautic\DashboardBundle\Event\GenerateWidgetDetailEvent;
    use Mautic\DashboardBundle\Event\WidgetDetailEvent;
    use Mautic\DashboardBundle\Event\WidgetTypeListEvent;

    public static function getSubscribedEvents(): array
    {
        return [
            WidgetTypeListEvent::class       => ['onWidgetListGenerate', 0],
            GenerateWidgetDetailEvent::class => ['onWidgetDetailGenerate', 0],
        ];
    }

    public function onWidgetDetailGenerate(WidgetDetailEvent $event): void
    {
        // Set the Widget template and data.
    }

PHP can't instantiate an abstract class, so code that creates a Widget detail event, such as a Plugin test, creates ``PreLoadWidgetDetailEvent`` or ``GenerateWidgetDetailEvent``. ``WidgetDetailEventFactory`` creates them with ``createPreLoad()`` and ``createGenerate()``.

.. vale off

FormBundle events
=================

.. vale on

Mautic dispatches the following FormBundle events by event class. The classes live in the ``Mautic\FormBundle\Event`` namespace:

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Event class
     - Description
   * - ``SubmissionEvent``
     - Dispatched when Mautic processes a Form submission.
   * - ``FormBuilderEvent``
     - Dispatched when Mautic collects the Form Field types, submit actions, and Form Field validations that bundles and Plugins add.
   * - ``ObjectCollectEvent``
     - Dispatched when Mautic collects the objects that Form Fields can map to.
   * - ``FieldCollectEvent``
     - Dispatched when Mautic collects the fields of an object that Form Fields can map to.

``FormEvents`` defines the ``FORM_ON_SUBMIT``, ``FORM_ON_BUILD``, ``ON_OBJECT_COLLECT``, and ``ON_FIELD_COLLECT`` constants, but Mautic doesn't dispatch these events under them. The ``FORM_ON_SUBMIT`` string value, ``mautic.form_on_submit``, is the Webhook event type for Form submissions, so Webhook configuration uses that string.

When Mautic saves or deletes a Form or Form Field, it dispatches the generic entity events described in :ref:`Entity save and delete events <entity save and delete events>`.

.. vale off

IntegrationsBundle events
=========================

.. vale on

Mautic dispatches every event in the ``Mautic\IntegrationsBundle\Event`` namespace by event class. Key ``getSubscribedEvents()`` on the event class, for example ``InternalObjectFindEvent::class`` or ``InternalObjectOwnerEvent::class``.

Mautic dispatches ``ConfigBeforeSaveEvent`` before it saves an Integration's configuration and ``ConfigAfterSaveEvent`` after it saves the configuration. Both extend the abstract ``ConfigSaveEvent``, which provides ``getIntegrationConfiguration()`` and ``getIntegration()``, so a listener method can type-hint ``ConfigSaveEvent``.

.. _leadbundle events dispatched by event class:

.. vale off

LeadBundle events
=================

.. vale on

Mautic dispatches the LeadBundle events for Contacts, Companies, Segments, Tag merges, import batches, and Contact exports by their event class. Key ``getSubscribedEvents()`` on ``EventClass::class``. The field column events live in the ``Mautic\LeadBundle\Field\Event`` namespace, and the other event classes in the following table live in the ``Mautic\LeadBundle\Event`` namespace:

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - Area
     - Event classes
   * - Contacts
     - ``LeadPreBatchSaveEvent``, ``LeadPostBatchSaveEvent``, ``LeadPreMergeEvent``, ``LeadPostMergeEvent``, ``LeadIdentifiedEvent``, ``LeadChangeEvent``, ``LeadUtmTagsEvent``, ``LeadChangeCompanyEvent``, ``CategoryChangeEvent``, ``ChannelSubscriptionChange``, ``DoNotContactAddEvent``, ``DoNotContactRemoveEvent``, ``PointsChangeEvent``, ``ContactIdentificationEvent``, ``LeadTimelineEvent``, ``LeadBuildSearchEvent``
   * - Companies
     - ``CompanyPreSaveEvent``, ``CompanyPostSaveEvent``, ``CompanyPreDeleteEvent``, ``CompanyPostDeleteEvent``, ``CompanySoftDeleteEvent``, ``CompanyPreMergeEvent``, ``CompanyPostMergeEvent``, ``CompanyBuildSearchEvent``
   * - Segments
     - ``ListPreUnpublishEvent``, ``ListDeleteEvent``, ``ListChangeEvent``, ``ListBatchChangeEvent``, ``ListPreProcessListEvent``
   * - Segment filters
     - ``LeadListFiltersChoicesEvent``, ``LeadListFilteringEvent``, ``LeadListFiltersOperatorsEvent``, ``LeadListFiltersDecoratorDelegateEvent``, ``LeadListMergeFiltersEvent``, ``LeadListQueryBuilderGeneratedEvent``, ``SegmentOperatorQueryBuilderEvent``, ``SegmentDictionaryGenerationEvent``, ``FormAdjustmentEvent``, ``TypeOperatorsEvent``, ``FieldOperatorsEvent``, ``ListFieldChoicesEvent``
   * - Field columns
     - ``AddColumnEvent``, ``AddColumnBackgroundEvent``, ``UpdateColumnEvent``, ``UpdateColumnBackgroundEvent``, ``DeleteColumnEvent``, ``DeleteColumnBackgroundEvent``
   * - Tag merges
     - ``TagPreMergeEvent``, ``TagPostMergeEvent``
   * - Imports
     - ``ImportInitEvent``, ``ImportMappingEvent``, ``ImportProcessEvent``, ``ImportValidateEvent``, ``ImportBatchProcessedEvent``
   * - Contact exports
     - ``ContactExportEvent``, ``ContactExportScheduledEvent``, ``ContactExportPrepareFileEvent``, ``ContactExportSendEmailEvent``, ``ContactExportEmailSentEvent``

Several lifecycle events share a base class, so a listener method can type-hint the base class. For example, ``LeadPreMergeEvent`` and ``LeadPostMergeEvent`` both extend ``LeadMergeEvent``. The following base classes are abstract, so code that creates one of these events, such as a Plugin test, creates the matching subclass from the preceding table:

* ``CompanyEvent``
* ``CompanyMergeEvent``
* ``ContactExportSchedulerEvent``
* ``ImportEvent``
* ``LeadListEvent``
* ``LeadMergeEvent``
* ``SaveBatchLeadsEvent``
* ``TagMergeEvent``

Mautic creates a separate event object for the events before and after a save, delete, or merge. A value that a listener stores on the earlier event object isn't available to listeners of the later one. Both events receive the same entity, such as the same ``Lead``, so changes that a listener makes to the entity carry over to the later event.

To react when Mautic saves or deletes a Contact, a Custom Field, a Segment, a Contact note, an import, a Tag, or a Contact's device, subscribe to the generic ``EntityPreSave``, ``EntityPostSave``, ``EntityPreDelete``, and ``EntityPostDelete`` events from the ``Mautic\CoreBundle\Event`` namespace, described in :ref:`Entity save and delete events <entity save and delete events>`. Return early when ``getEntity()`` doesn't return the entity your listener handles, such as a ``Mautic\LeadBundle\Entity\Lead``, a ``Mautic\LeadBundle\Entity\LeadField``, a ``Mautic\LeadBundle\Entity\LeadList``, a ``Mautic\LeadBundle\Entity\LeadNote``, or a ``Mautic\LeadBundle\Entity\Import``. Mautic also dispatches ``EntityPreSave`` and ``EntityPostSave`` when it creates a Contact to track a new visitor. Form Fields go through the same generic events, so a Custom Field listener receives them too.

Segments also have two dedicated events, ``ListPreUnpublishEvent`` and ``ListDeleteEvent``, which extend ``LeadListEvent``. Read the Segment from them with ``getList()``. Mautic dispatches ``ListPreUnpublishEvent`` before it turns off an active Segment. When a User deletes a Segment, Mautic dispatches ``EntityPreDelete``, marks the Segment as deleted, and then dispatches ``ListDeleteEvent``. Mautic dispatches ``EntityPostDelete`` for the Segment only when it removes the Segment from the database. That happens right after ``ListDeleteEvent``, or later when the ``mautic:segment:delete`` command runs if the ``delete_segment_in_background`` setting is on.

``LeadPreBatchSaveEvent`` and ``LeadPostBatchSaveEvent`` wrap the generic events for each Contact in the batch. Their ``getLeadsEvents()`` method returns those events, so read each Contact with ``getEntity()``.

The following ``LeadEvents`` constants hold Webhook event types. Mautic doesn't dispatch events under these names, so subscribe to the event class:

.. list-table::
   :header-rows: 1
   :widths: 50 50

   * - Webhook event type constant
     - Event class to subscribe to
   * - ``LEAD_POST_SAVE``
     - ``Mautic\CoreBundle\Event\EntityPostSave``
   * - ``LEAD_POST_DELETE``
     - ``Mautic\CoreBundle\Event\EntityPostDelete``
   * - ``LEAD_POINTS_CHANGE``
     - ``PointsChangeEvent``
   * - ``LEAD_COMPANY_CHANGE``
     - ``LeadChangeCompanyEvent``
   * - ``LEAD_LIST_CHANGE``
     - ``ListChangeEvent``
   * - ``CHANNEL_SUBSCRIPTION_CHANGED``
     - ``ChannelSubscriptionChange``
   * - ``COMPANY_POST_SAVE``
     - ``CompanyPostSaveEvent``
   * - ``COMPANY_POST_DELETE``
     - ``CompanyPostDeleteEvent``

.. vale off

UserBundle events
=================

.. vale on

Mautic dispatches the following UserBundle events by event class. The classes live in the ``Mautic\UserBundle\Event`` namespace:

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Event class
     - Description
   * - ``LoginEvent``
     - Dispatched when a User logs in.
   * - ``LogoutEvent``
     - Dispatched when a User logs out.
   * - ``PreAuthenticationEvent``
     - Dispatched when Mautic asks a Plugin to authenticate a login request with an external service.
   * - ``FormAuthenticationEvent``
     - Dispatched when Mautic asks a Plugin to authenticate the username and password that a User enters to log in.
   * - ``AuthenticationContentEvent``
     - Dispatched when Mautic renders the login screen, so a listener can add HTML to it.
   * - ``PasswordStrengthValidateEvent``
     - Dispatched when Mautic validates the strength of a password.

``AuthenticationEvent`` is an abstract base class for ``PreAuthenticationEvent`` and ``FormAuthenticationEvent``. A listener method can type-hint the base class, but code that creates one of these events, such as a Plugin test, creates the concrete subclass.

To react when Mautic saves or deletes a User or Role, subscribe to the generic entity events described in :ref:`Entity save and delete events <entity save and delete events>`. Mautic also dispatches ``EntityPreSave`` and ``EntityPostSave`` when it creates a User during an OpenID Connect login, or when an authentication Plugin creates or updates a User during login.

.. vale off

WebhookBundle events
====================

.. vale on

Mautic dispatches the following WebhookBundle events by event class. The classes live in the ``Mautic\WebhookBundle\Event`` namespace:

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Event class
     - Description
   * - ``WebhookBuilderEvent``
     - Dispatched when Mautic collects the Webhook event types that bundles and Plugins add.
   * - ``WebhookQueueEvent``
     - Dispatched when Mautic creates a Webhook queue entry, before it saves the entry.
   * - ``WebhookRequestEvent``
     - Dispatched before Mautic sends the request for a Campaign's Webhook action.
   * - ``WebhookNotificationEvent``
     - Dispatched before Mautic sends a notification Email about a Webhook. A listener can stop the notification.
   * - ``WebhookKillEvent``
     - Dispatched after Mautic stops a failing Webhook by deactivating it.

To react when Mautic saves or deletes a Webhook, subscribe to the generic entity events described in :ref:`Entity save and delete events <entity save and delete events>`.

.. vale off

DynamicContentBundle, MauticFocusBundle, StageBundle, and StatsBundle events
============================================================================

.. vale on

Mautic dispatches the following events by event class:

.. list-table::
   :header-rows: 1
   :widths: 50 50

   * - Event class
     - Description
   * - ``Mautic\DynamicContentBundle\Event\ContactFiltersEvaluateEvent``
     - Dispatched when Mautic evaluates the filters of a Dynamic Content item for a Contact.
   * - ``MauticPlugin\MauticFocusBundle\Event\FocusViewEvent``
     - Dispatched when Mautic records a view of a Focus Item.
   * - ``Mautic\StageBundle\Event\StageBuilderEvent``
     - Dispatched when Mautic collects the Stage actions that bundles and Plugins add.
   * - ``Mautic\StatsBundle\Event\AggregateStatRequestEvent``
     - Dispatched when Mautic fetches aggregate statistics for a date range.

MauticFocusBundle is a Plugin under ``plugins/``, so its event classes use the ``MauticPlugin`` top-level namespace. When Mautic saves or deletes a Stage or Focus Item, it dispatches the generic entity events described in :ref:`Entity save and delete events <entity save and delete events>`. Mautic dispatches the Focus Item token replacement event by its class, ``MauticPlugin\MauticFocusBundle\Event\FocusTokenReplacementEvent``.

.. _entity save and delete events:

Entity save and delete events
*****************************

Some Mautic models don't define save and delete events of their own. For these models, the base ``Mautic\CoreBundle\Model\FormModel`` dispatches four generic events from the ``Mautic\CoreBundle\Event`` namespace by class name:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Event class
     - When Mautic dispatches it
   * - ``EntityPreSave``
     - Before Mautic saves the entity to the database
   * - ``EntityPostSave``
     - After Mautic saves the entity to the database
   * - ``EntityPreDelete``
     - Before Mautic deletes the entity
   * - ``EntityPostDelete``
     - After Mautic deletes the entity

Mautic dispatches these events for entities including the following:

* ``Mautic\AssetBundle\Entity\Asset``
* ``Mautic\CampaignBundle\Entity\Campaign``
* ``Mautic\CategoryBundle\Entity\Category``
* ``Mautic\ChannelBundle\Entity\Message``
* ``Mautic\ChannelBundle\Entity\MessageQueue``
* ``Mautic\DynamicContentBundle\Entity\DynamicContent``
* ``Mautic\EmailBundle\Entity\Email``
* ``Mautic\FormBundle\Entity\Field``
* ``Mautic\FormBundle\Entity\Form``
* ``Mautic\LeadBundle\Entity\Import``
* ``Mautic\LeadBundle\Entity\Lead``
* ``Mautic\LeadBundle\Entity\LeadDevice``
* ``Mautic\LeadBundle\Entity\LeadField``
* ``Mautic\LeadBundle\Entity\LeadList``
* ``Mautic\LeadBundle\Entity\LeadNote``
* ``Mautic\LeadBundle\Entity\Tag``
* ``Mautic\NotificationBundle\Entity\Notification``
* ``Mautic\PageBundle\Entity\Page``
* ``Mautic\PointBundle\Entity\Group``
* ``Mautic\PointBundle\Entity\Point``
* ``Mautic\PointBundle\Entity\Trigger``
* ``Mautic\ReportBundle\Entity\Report``
* ``Mautic\SmsBundle\Entity\Sms``
* ``Mautic\StageBundle\Entity\Stage``
* ``Mautic\UserBundle\Entity\Role``
* ``Mautic\UserBundle\Entity\User``
* ``Mautic\WebhookBundle\Entity\Webhook``
* ``MauticPlugin\MauticFocusBundle\Entity\Focus``

Models that dispatch save and delete events of their own, such as ``Mautic\LeadBundle\Model\CompanyModel``, dispatch only those events and not the generic ones.

All four events extend ``Mautic\CoreBundle\Event\AbstractEntityEvent``, which provides these methods:

* ``getEntity()`` returns the entity that Mautic saves or deletes.
* ``isNew()`` returns ``true`` when Mautic saves a new entity.
* ``getChanges()`` returns the changes recorded on the entity.
* ``addDependencyError()`` records a message that explains why Mautic can't delete the entity.
* ``getDependencyErrors()`` returns the messages that listeners recorded.

``getEntity()`` is the only method that returns the entity, and the event has no setter, so an ``EntityPreSave`` listener changes the entity it receives in place rather than replacing it. To stop a delete, for example because other items still use the entity, call ``addDependencyError()`` in an ``EntityPreDelete`` listener. Mautic then doesn't delete the entity and throws a ``Mautic\CoreBundle\Exception\DeleteEntityDependencyException`` that carries the messages. When a User deletes several entities at once, Mautic skips each entity that has a dependency error, deletes the others, and then throws a ``Mautic\CoreBundle\Exception\DeleteEntitiesDependencyException``.

A listener receives these events for every entity type that uses them, so test the class of the entity and return early when it isn't the one your Plugin handles. The event Mautic dispatches after a save or delete is a separate object from the one it dispatches before it, but it carries over the changes the earlier event recorded, so ``getChanges()`` returns the same changes in both. Other values that a listener sets on the earlier event aren't available on the later one. After a delete, the entity's ``deletedId`` property holds the ID it had before Mautic deleted it.

.. code-block:: php

    <?php
    // plugins/HelloWorldBundle/EventListener/TagSubscriber.php

    declare(strict_types=1);

    namespace MauticPlugin\HelloWorldBundle\EventListener;

    use Mautic\CoreBundle\Event\EntityPostDelete;
    use Mautic\CoreBundle\Event\EntityPostSave;
    use Mautic\LeadBundle\Entity\Tag;
    use Symfony\Component\EventDispatcher\EventSubscriberInterface;

    final class TagSubscriber implements EventSubscriberInterface
    {
        public static function getSubscribedEvents(): array
        {
            return [
                EntityPostSave::class   => ['onEntityPostSave', 0],
                EntityPostDelete::class => ['onEntityPostDelete', 0],
            ];
        }

        public function onEntityPostSave(EntityPostSave $event): void
        {
            $tag = $event->getEntity();
            if (!$tag instanceof Tag) {
                return;
            }

            if ($event->isNew()) {
                // do something with the new Tag
            }
        }

        public function onEntityPostDelete(EntityPostDelete $event): void
        {
            $tag = $event->getEntity();
            if (!$tag instanceof Tag) {
                return;
            }

            $deletedId = $tag->deletedId;

            // do something
        }
    }

Custom events
*************

A Plugin can create and dispatch its own events. Since Symfony 4.3, the event class name is the event name, so a custom event doesn't need a separate class of event name constants.

Custom events require the following:

#. An event class that extends ``Symfony\Contracts\EventDispatcher\Event``. The event object contains all data required for listeners to process the event.

   .. code-block:: php

       <?php
       // plugins\HelloWorldBundle\Event\ArmageddonEvent.php

       namespace MauticPlugin\HelloWorldBundle\Event;

       use MauticPlugin\HelloWorldBundle\Entity\World;
       use Symfony\Contracts\EventDispatcher\Event;

       final class ArmageddonEvent extends Event
       {
           private bool $falseAlarm = false;

           public function __construct(private World $world)
           {
           }

           public function shouldPanic(): bool
           {
               return 'earth' === $this->world->getName();
           }

           public function setIsFalseAlarm(): void
           {
               $this->falseAlarm = true;
           }

           public function getIsFalseAlarm(): bool
           {
               return $this->falseAlarm;
           }
       }

#. The code that dispatches the event object through the ``event_dispatcher`` service. Pass the event object as the only argument.

   .. code-block:: php

       <?php

       // $dispatcher is an injected Symfony\Component\EventDispatcher\EventDispatcherInterface
       if ($dispatcher->hasListeners(ArmageddonEvent::class)) {
           $event = $dispatcher->dispatch(new ArmageddonEvent($world));

           if ($event->shouldPanic()) {
               throw new \Exception('Run for the hills!');
           }
       }

   Don't pass an event name as a second argument, as in ``$dispatcher->dispatch($event, HelloWorldEvents::ARMAGEDDON)``. Mautic's static analysis rules flag that call as a ``mautic.singleArgumentDispatch`` error when you run ``composer phpstan`` on your Plugin.

#. Subscribers that listen on the event class.

   .. code-block:: php

       <?php
       // plugins\HelloWorldBundle\EventListener\ArmageddonSubscriber.php

       namespace MauticPlugin\HelloWorldBundle\EventListener;

       use MauticPlugin\HelloWorldBundle\Event\ArmageddonEvent;
       use Symfony\Component\EventDispatcher\EventSubscriberInterface;

       final class ArmageddonSubscriber implements EventSubscriberInterface
       {
           public static function getSubscribedEvents(): array
           {
               return [
                   ArmageddonEvent::class => ['onArmageddon', 0],
               ];
           }

           public function onArmageddon(ArmageddonEvent $event): void
           {
               // do something
           }
       }

Tag merge events
****************

Mautic dispatches events when two Tags merge. Use these events to sync Tag changes to external systems, log merge operations, or trigger custom business logic.

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Event class
     - Description
   * - ``Mautic\LeadBundle\Event\TagPreMergeEvent``
     - Dispatched before two Tags merge.
   * - ``Mautic\LeadBundle\Event\TagPostMergeEvent``
     - Dispatched after two Tags merge.

Both event classes extend ``Mautic\LeadBundle\Event\TagMergeEvent`` and provide the following methods:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Method
     - Description
   * - ``getPrimaryTag()``
     - Returns the Tag entity that remains after the merge.
   * - ``getSecondaryTag()``
     - Returns the Tag entity that merges into the primary Tag and then gets deleted.

Example subscriber
==================

.. code-block:: php

    <?php
    // plugins/HelloWorldBundle/EventListener/TagMergeSubscriber.php

    declare(strict_types=1);

    namespace MauticPlugin\HelloWorldBundle\EventListener;

    use Mautic\LeadBundle\Event\TagPostMergeEvent;
    use Mautic\LeadBundle\Event\TagPreMergeEvent;
    use Psr\Log\LoggerInterface;
    use Symfony\Component\EventDispatcher\EventSubscriberInterface;

    final class TagMergeSubscriber implements EventSubscriberInterface
    {
        public function __construct(private LoggerInterface $logger)
        {
        }

        public static function getSubscribedEvents(): array
        {
            return [
                TagPreMergeEvent::class  => ['onTagPreMerge', 0],
                TagPostMergeEvent::class => ['onTagPostMerge', 0],
            ];
        }

        public function onTagPreMerge(TagPreMergeEvent $event): void
        {
            $primaryTag   = $event->getPrimaryTag();
            $secondaryTag = $event->getSecondaryTag();

            $this->logger->info(sprintf(
                'About to merge tag "%s" into "%s"',
                $secondaryTag->getTag(),
                $primaryTag->getTag()
            ));
        }

        public function onTagPostMerge(TagPostMergeEvent $event): void
        {
            $primaryTag   = $event->getPrimaryTag();
            $secondaryTag = $event->getSecondaryTag();

            $this->logger->info(sprintf(
                'Tag "%s" merged into "%s"',
                $secondaryTag->getTag(),
                $primaryTag->getTag()
            ));

            // Sync to external CRM, analytics platform, etc.
        }
    }
