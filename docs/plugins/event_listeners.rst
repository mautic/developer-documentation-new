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

Mautic 8: class-name event dispatch
===================================

Since Mautic 8, CoreBundle dispatches selected events by the event object, following the Symfony 4.3+ convention, so you subscribe on ``EventClass::class`` instead of the ``CoreEvents`` string constant.

A subscriber still keyed on the old constant or the raw string silently receives nothing - no error, no log entry.

To find the name Mautic dispatches an event under, and to confirm a re-key, run ``bin/console debug:event-dispatcher``, optionally passing the event class:

.. code-block:: console

    bin/console debug:event-dispatcher "Mautic\CoreBundle\Event\MenuEvent"

:xref:`UPGRADE_GUIDE_8` maps each old CoreBundle event name and ``CoreEvents`` constant to its new event class.

.. note::

   In Mautic 8, Mautic dispatches the ``ContactFiltersEvaluateEvent`` by class name, so key ``getSubscribedEvents()`` on ``ContactFiltersEvaluateEvent::class``. See :ref:`Mautic 8 class-name event dispatch <Mautic 8 class-name event dispatch>` for the general rationale.

.. note::

   The ``Mautic\UserBundle`` events follow the :ref:`Mautic 8 class-name event dispatch <Mautic 8 class-name event dispatch>` rule, and Mautic 8 removes the ``Mautic\UserBundle\UserEvents`` class. A subscriber that still references a ``UserEvents`` constant, such as ``UserEvents::USER_POST_SAVE`` or ``UserEvents::USER_LOGIN``, raises a ``Class "Mautic\UserBundle\UserEvents" not found`` error. Key ``getSubscribedEvents()`` on the event class in the ``Mautic\UserBundle\Event`` namespace instead.

   To react when Mautic saves or deletes a User or Role, subscribe to the generic entity events described in :ref:`Entity save and delete events <entity save and delete events>`. Mautic also dispatches ``EntityPreSave`` and ``EntityPostSave`` when it creates a User during an OpenID Connect login, or when an authentication Plugin creates or updates a User during login.

   The authentication events map to these event classes:

   .. list-table::
      :header-rows: 1
      :widths: 50 50

      * - Removed ``UserEvents`` constant
        - Event class
      * - ``USER_LOGIN``
        - ``LoginEvent``
      * - ``USER_LOGOUT``
        - ``LogoutEvent``
      * - ``USER_PRE_AUTHENTICATION``
        - ``PreAuthenticationEvent``
      * - ``USER_FORM_AUTHENTICATION``
        - ``FormAuthenticationEvent``
      * - ``USER_AUTHENTICATION_CONTENT``
        - ``AuthenticationContentEvent``
      * - ``USER_PASSWORD_STRENGTH_VALIDATION``
        - ``PasswordStrengthValidateEvent``

   Mautic previously dispatched ``AuthenticationEvent`` under both the ``USER_PRE_AUTHENTICATION`` and ``USER_FORM_AUTHENTICATION`` names. ``AuthenticationEvent`` is now an abstract base class for ``PreAuthenticationEvent`` and ``FormAuthenticationEvent``, so a listener method can keep its ``AuthenticationEvent`` type hint. Code that creates an ``AuthenticationEvent`` with ``new``, such as a Plugin test, must create one of the subclasses instead. Mautic also removes the ``USER_FORM_POST_LOCAL_PASSWORD_AUTHENTICATION`` constant without a replacement, because Mautic never dispatched an event under it.

   The ``UPGRADE-8.0.md`` guide lists each removed constant with its replacement event class.

.. note::

   Starting in Mautic 8, Mautic dispatches some events by their event class rather than the ``*Events`` string constant. See :ref:`Mautic 8 class-name event dispatch <Mautic 8 class-name event dispatch>`.

Form, Integration, and Focus events dispatched by class name in Mautic 8
========================================================================

Nine events across three bundles moved to class-name dispatch in Mautic 8. Those bundles are FormBundle, IntegrationsBundle, and MauticFocusBundle. You now subscribe using the event class shown in the table below.

.. list-table::
   :header-rows: 1
   :widths: 10 30 30 30

   * - Bundle
     - Old event name
     - Constant
     - New event class
   * - FormBundle
     - ``mautic.form_on_submit``
     - ``FormEvents::FORM_ON_SUBMIT``
     - ``Mautic\FormBundle\Event\SubmissionEvent``
   * - FormBundle
     - ``mautic.form_on_build``
     - ``FormEvents::FORM_ON_BUILD``
     - ``Mautic\FormBundle\Event\FormBuilderEvent``
   * - FormBundle
     - ``mautic.form.on_object_collect``
     - ``FormEvents::ON_OBJECT_COLLECT``
     - ``Mautic\FormBundle\Event\ObjectCollectEvent``
   * - FormBundle
     - ``mautic.form.on_field_collect``
     - ``FormEvents::ON_FIELD_COLLECT``
     - ``Mautic\FormBundle\Event\FieldCollectEvent``
   * - IntegrationsBundle
     - ``mautic.integration.INTEGRATION_FIND_INTERNAL_RECORDS``
     - ``IntegrationEvents::INTEGRATION_FIND_INTERNAL_RECORDS``
     - ``Mautic\IntegrationsBundle\Event\InternalObjectFindEvent``
   * - IntegrationsBundle
     - ``mautic.integration.INTEGRATION_FIND_OWNER_IDS``
     - ``IntegrationEvents::INTEGRATION_FIND_OWNER_IDS``
     - ``Mautic\IntegrationsBundle\Event\InternalObjectOwnerEvent``
   * - IntegrationsBundle
     - ``mautic.integration.config_before_save``
     - ``IntegrationEvents::INTEGRATION_CONFIG_BEFORE_SAVE``
     - ``Mautic\IntegrationsBundle\Event\ConfigBeforeSaveEvent``
   * - IntegrationsBundle
     - ``mautic.integration.config_after_save``
     - ``IntegrationEvents::INTEGRATION_CONFIG_AFTER_SAVE``
     - ``Mautic\IntegrationsBundle\Event\ConfigAfterSaveEvent``
   * - MauticFocusBundle
     - ``mautic.focus.on_view``
     - ``FocusEvents::FOCUS_ON_VIEW``
     - ``MauticPlugin\MauticFocusBundle\Event\FocusViewEvent``

The FormBundle event classes live in the ``Mautic\FormBundle\Event`` namespace and the IntegrationsBundle event classes in the ``Mautic\IntegrationsBundle\Event`` namespace, both under ``app/bundles/``. MauticFocusBundle is a Plugin under ``plugins/``, so its event class is in the ``MauticPlugin\MauticFocusBundle\Event`` namespace. Note the different top-level namespace.

Only these nine events changed. Mautic keeps an event as a string constant when several event names share one event object, or when the event crosses bundle boundaries, so those events still dispatch by the string name. For example, FormBundle's create, read, update, and delete group constants share one event object. For those, the guidance in the :ref:`Available events <Plugins/event_listeners:Available events>` intro to always use the event constants still holds.

The IntegrationsBundle configuration save events used to follow that rule too, because the before-save and after-save names shared one ``ConfigSaveEvent``. Mautic 8 gives each its own class and removes both constants, so update these subscribers as follows:

* Key ``getSubscribedEvents()`` on ``ConfigBeforeSaveEvent::class`` or ``ConfigAfterSaveEvent::class``. A subscriber still keyed on the raw string, such as ``mautic.integration.config_before_save``, silently receives nothing.
* Remove references to ``IntegrationEvents::INTEGRATION_CONFIG_BEFORE_SAVE`` and ``IntegrationEvents::INTEGRATION_CONFIG_AFTER_SAVE``. Mautic 8 removes the ``Mautic\IntegrationsBundle\IntegrationEvents`` class, so code that still references either constant raises a ``Class "Mautic\IntegrationsBundle\IntegrationEvents" not found`` error.
* Type-hint your listener method on the concrete subclass. ``ConfigSaveEvent`` is now abstract, but both subclasses keep its ``getIntegrationConfiguration()`` and ``getIntegration()`` methods.

.. warning::

   * The string value of ``FormEvents::FORM_ON_SUBMIT`` is ``mautic.form_on_submit``, which is also the persisted Webhook event-type identifier in ``WebhookSubscriber``. Only the event-dispatch subscription moved to ``SubmissionEvent::class``. This change doesn't affect Webhook configuration or the type identifier, so only your event-subscription code needs to change.
   * ``FocusEventTypes::FOCUS_ON_VIEW`` is a separate stat-type identifier, and the change doesn't affect it. Only ``FocusEvents::FOCUS_ON_VIEW`` converted to class-name dispatch. Don't confuse the two.

The following partial subscribers show the change for the FormBundle ``SubmissionEvent``. Each is a fragment, and only the ``getSubscribedEvents()`` key changes. Here's the pre-Mautic 8 subscriber:

.. code-block:: php

    <?php
    // plugins/HelloWorldBundle/EventListener/FormSubmitSubscriber.php

    namespace MauticPlugin\HelloWorldBundle\EventListener;

    use Mautic\FormBundle\Event\SubmissionEvent;
    use Mautic\FormBundle\FormEvents;
    use Symfony\Component\EventDispatcher\EventSubscriberInterface;

    final class FormSubmitSubscriber implements EventSubscriberInterface
    {
        public static function getSubscribedEvents(): array
        {
            return [
                FormEvents::FORM_ON_SUBMIT => ['onFormSubmit', 0],
            ];
        }

        public function onFormSubmit(SubmissionEvent $event): void
        {
            // ...
        }
    }
    // ...

Here's the Mautic 8 subscriber:

.. code-block:: php

    <?php
    // plugins/HelloWorldBundle/EventListener/FormSubmitSubscriber.php

    namespace MauticPlugin\HelloWorldBundle\EventListener;

    use Mautic\FormBundle\Event\SubmissionEvent;
    use Symfony\Component\EventDispatcher\EventSubscriberInterface;

    final class FormSubmitSubscriber implements EventSubscriberInterface
    {
        public static function getSubscribedEvents(): array
        {
            return [
                SubmissionEvent::class => ['onFormSubmit', 0],
            ];
        }

        public function onFormSubmit(SubmissionEvent $event): void
        {
            // ...
        }
    }
    // ...

.. tip::

   Run ``bin/console debug:event-dispatcher`` to list the listeners registered for an event, optionally passing the event class to scope the output to one event. Run it before and after re-keying to confirm the subscriber binds to the new event-class name.

   .. code-block:: console

      bin/console debug:event-dispatcher
      bin/console debug:event-dispatcher Mautic\FormBundle\Event\SubmissionEvent

.. note::

   Starting in Mautic 8, Mautic dispatches the LeadBundle events listed below by their event class rather than the ``LeadEvents::*`` string constant, so you subscribe to the event class shown in the table. For the general convention and how to re-key an affected subscriber or tagged listener, see :ref:`Mautic 8 class-name event dispatch <Mautic 8 class-name event dispatch>`.

LeadBundle events dispatched by class name in Mautic 8
======================================================

.. list-table::
   :header-rows: 1
   :widths: 34 33 33

   * - Old event name
     - ``LeadEvents`` constant
     - New event class
   * - ``mautic.lead_utmtags_add``
     - ``LEAD_UTMTAGS_ADD``
     - ``LeadUtmTagsEvent``
   * - ``mautic.lead_category_change``
     - ``LEAD_CATEGORY_CHANGE``
     - ``CategoryChangeEvent``
   * - ``mautic.lead_channel_subscription_changed``
     - ``CHANNEL_SUBSCRIPTION_CHANGED``
     - ``ChannelSubscriptionChange``
   * - ``mautic.lead_build_search_commands``
     - ``LEAD_BUILD_SEARCH_COMMANDS``
     - ``LeadBuildSearchEvent``
   * - ``mautic.company_build_search_commands``
     - ``COMPANY_BUILD_SEARCH_COMMANDS``
     - ``CompanyBuildSearchEvent``
   * - ``mautic.adjust_filter_form_type_for_field``
     - ``ADJUST_FILTER_FORM_TYPE_FOR_FIELD``
     - ``FormAdjustmentEvent``
   * - ``mautic.collect_operators_for_field_type``
     - ``COLLECT_OPERATORS_FOR_FIELD_TYPE``
     - ``TypeOperatorsEvent``
   * - ``mautic.collect_operators_for_field``
     - ``COLLECT_OPERATORS_FOR_FIELD``
     - ``FieldOperatorsEvent``
   * - ``mautic.collect_filter_choices_for_list_field_type``
     - ``COLLECT_FILTER_CHOICES_FOR_LIST_FIELD_TYPE``
     - ``ListFieldChoicesEvent``
   * - ``mautic.list_filters_delegate_decorator``
     - ``SEGMENT_ON_DECORATOR_DELEGATE``
     - ``LeadListFiltersDecoratorDelegateEvent``
   * - ``mautic.list_filters_merge``
     - ``LIST_FILTERS_MERGE``
     - ``LeadListMergeFiltersEvent``
   * - ``mautic.list_filters_operators_on_generate``
     - ``LIST_FILTERS_OPERATORS_ON_GENERATE``
     - ``LeadListFiltersOperatorsEvent``
   * - ``mautic.list_filters_operator_querybuilder_on_generate``
     - ``LIST_FILTERS_OPERATOR_QUERYBUILDER_ON_GENERATE``
     - ``SegmentOperatorQueryBuilderEvent``
   * - ``mautic.list_filters_querybuilder_generated``
     - ``LIST_FILTERS_QUERYBUILDER_GENERATED``
     - ``LeadListQueryBuilderGeneratedEvent``
   * - ``mautic.lead_import_on_initialize``
     - ``IMPORT_ON_INITIALIZE``
     - ``ImportInitEvent``
   * - ``mautic.lead_import_on_field_mapping``
     - ``IMPORT_ON_FIELD_MAPPING``
     - ``ImportMappingEvent``
   * - ``mautic.lead_import_on_process``
     - ``IMPORT_ON_PROCESS``
     - ``ImportProcessEvent``
   * - ``mautic.lead_import_on_validate``
     - ``IMPORT_ON_VALIDATE``
     - ``ImportValidateEvent``
   * - ``mautic.lead_field_pre_add_column``
     - ``LEAD_FIELD_PRE_ADD_COLUMN``
     - ``AddColumnEvent``
   * - ``mautic.lead_field_pre_add_column_background_job``
     - ``LEAD_FIELD_PRE_ADD_COLUMN_BACKGROUND_JOB``
     - ``AddColumnBackgroundEvent``
   * - ``mautic.lead_field_pre_update_column``
     - ``LEAD_FIELD_PRE_UPDATE_COLUMN``
     - ``UpdateColumnEvent``
   * - ``mautic.lead_field_pre_update_column_background_job``
     - ``LEAD_FIELD_PRE_UPDATE_COLUMN_BACKGROUND_JOB``
     - ``UpdateColumnBackgroundEvent``
   * - ``mautic.lead_field_pre_delete_column``
     - ``LEAD_FIELD_PRE_DELETE_COLUMN``
     - ``DeleteColumnEvent``
   * - ``mautic.lead_field_pre_delete_column_background_job``
     - ``LEAD_FIELD_PRE_DELETE_COLUMN_BACKGROUND_JOB``
     - ``DeleteColumnBackgroundEvent``

Six field-column classes live in the ``Mautic\LeadBundle\Field\Event`` namespace:

* ``AddColumnEvent``
* ``AddColumnBackgroundEvent``
* ``UpdateColumnEvent``
* ``UpdateColumnBackgroundEvent``
* ``DeleteColumnEvent``
* ``DeleteColumnBackgroundEvent``

The other 18 live in the ``Mautic\LeadBundle\Event`` namespace.

``CHANNEL_SUBSCRIPTION_CHANGED`` is the one exception to watch. Its event dispatch and subscription move to the ``ChannelSubscriptionChange`` event class, but its string value ``mautic.lead_channel_subscription_changed`` stays the Webhook type identifier. Webhook configuration and receivers keep working, so you only need to change your event-subscription code.

These illustrative fragments show the change inside an existing subscriber's ``getSubscribedEvents()`` method, using the ``LEAD_BUILD_SEARCH_COMMANDS`` event. Before Mautic 8, the subscriber keys on the constant:

.. code-block:: php

    <?php

    use Mautic\LeadBundle\LeadEvents;

    public static function getSubscribedEvents(): array
    {
        return [
            LeadEvents::LEAD_BUILD_SEARCH_COMMANDS => ['onBuildSearchCommands', 0],
        ];
    }

In Mautic 8, the subscriber keys on the event class:

.. code-block:: php

    <?php

    use Mautic\LeadBundle\Event\LeadBuildSearchEvent;

    public static function getSubscribedEvents(): array
    {
        return [
            LeadBuildSearchEvent::class => ['onBuildSearchCommands', 0],
        ];
    }

.. tip::

   To list the listeners registered for an event, run the Symfony console command ``bin/console debug:event-dispatcher``, optionally passing the event class to list only that event's listeners. Run it before and after re-keying a subscriber to confirm the subscriber now appears under the new event-class name.

.. note::

   The ``Mautic\AssetBundle\AssetEvents`` family follows the :ref:`Mautic 8 class-name event dispatch <Mautic 8 class-name event dispatch>` rule. Key ``getSubscribedEvents()`` on the event class - for example ``AssetLoadEvent::class`` in the ``Mautic\AssetBundle\Event`` namespace - not on the ``AssetEvents::*`` constant or the raw string name such as ``mautic.asset_on_load``. Mautic also removed the dead ``ASSET_ON_UPLOAD`` constant, which it never dispatched or listened to.

The following table is the complete migration reference for AssetBundle event subscribers. It maps each old event name and ``AssetEvents`` constant to its new event class. All new event classes live in the ``Mautic\AssetBundle\Event`` namespace, and ``app/bundles/AssetBundle/AssetEvents.php`` defines the constants.

.. list-table::
   :header-rows: 1
   :widths: 40 35 25

   * - Old event name
     - AssetEvents constant
     - New event class
   * - ``mautic.asset_on_load``
     - ``AssetEvents::ASSET_ON_LOAD``
     - ``AssetLoadEvent``
   * - ``mautic.asset_on_remote_browse``
     - ``AssetEvents::ASSET_ON_REMOTE_BROWSE``
     - ``RemoteAssetBrowseEvent``

To react when Mautic saves or deletes an Asset, subscribe to the generic ``EntityPreSave``, ``EntityPostSave``, ``EntityPreDelete``, and ``EntityPostDelete`` events in the ``Mautic\CoreBundle\Event`` namespace. Return early when ``getEntity()`` doesn't return a ``Mautic\AssetBundle\Entity\Asset``.

.. note::

   The WebhookBundle applies the :ref:`Mautic 8 class-name event dispatch <Mautic 8 class-name event dispatch>` change. Mautic 8 converted only ``WebhookBuilderEvent``, ``WebhookQueueEvent``, and ``WebhookRequestEvent``, so key ``getSubscribedEvents()`` on the event class, for example ``WebhookBuilderEvent::class``, not on the matching ``Mautic\WebhookBundle\WebhookEvents`` constant.

   To react when Mautic saves or deletes a Webhook, subscribe to the generic entity events described in :ref:`Entity save and delete events <entity save and delete events>`. When Mautic stops a failing Webhook, it dispatches ``WebhookKillEvent`` by class name.

.. note::

   In Mautic 8, every ``Mautic\IntegrationsBundle\Event`` event dispatches by the event object alone, and Mautic removes the ``Mautic\IntegrationsBundle\IntegrationEvents`` class. Key ``getSubscribedEvents()`` on the event class, for example ``InternalObjectEvent::class`` or ``InternalObjectFindEvent::class``. A subscriber that still references an ``IntegrationEvents`` constant raises a ``Class "Mautic\IntegrationsBundle\IntegrationEvents" not found`` error, and a subscriber keyed on a raw string name such as ``mautic.integration.INTEGRATION_FIND_INTERNAL_RECORDS`` silently receives nothing. For why this changed and what breaks if you don't re-key, see :ref:`Mautic 8 class-name event dispatch <Mautic 8 class-name event dispatch>`.

.. vale off

Since Mautic 8, some bundles dispatch an event by the event object alone rather than by a string constant, so you key ``getSubscribedEvents()`` on the event class. See :ref:`Mautic 8 class-name event dispatch <Mautic 8 class-name event dispatch>` for the general rule. The following content covers the StageBundle, DashboardBundle, and StatsBundle events.

.. note::

   Since Mautic 8, Mautic dispatches ``Mautic\StageBundle\Event\StageBuilderEvent`` by the event object alone. Key ``getSubscribedEvents()`` on ``StageBuilderEvent::class``, not on ``StageEvents::STAGE_ON_BUILD`` or the string ``mautic.stage_on_build``. Those constants remain for backward compatibility but no longer dispatch this event. Mautic still dispatches ``STAGE_ON_ACTION`` and ``ON_CAMPAIGN_BATCH_ACTION`` by their string constants. When Mautic saves or deletes a Stage, it dispatches the generic ``EntityPreSave``, ``EntityPostSave``, ``EntityPreDelete``, and ``EntityPostDelete`` events from the ``Mautic\CoreBundle\Event`` namespace. Return early when ``getEntity()`` doesn't return a ``Mautic\StageBundle\Entity\Stage``.

   .. code-block:: php

      return [
          StageBuilderEvent::class => ['onStageBuild', 0],
          // ...
      ];

.. vale on

.. note::

   The DashboardBundle applies the :ref:`Mautic 8 class-name event dispatch <Mautic 8 class-name event dispatch>` change to all four Widget events and removes the ``Mautic\DashboardBundle\DashboardEvents`` class. A subscriber that still references a ``DashboardEvents`` constant raises a ``Class "Mautic\DashboardBundle\DashboardEvents" not found`` error, and a subscriber keyed on a raw string name such as ``mautic.dashboard_on_widget_detail_generate`` silently receives nothing.

The following table maps each old event name and ``DashboardEvents`` constant to the event class to key ``getSubscribedEvents()`` on. All event classes live in the ``Mautic\DashboardBundle\Event`` namespace:

.. list-table::
   :header-rows: 1
   :widths: 40 35 25

   * - Old event name
     - Removed ``DashboardEvents`` constant
     - New event class
   * - ``mautic.dashboard_on_widget_list_generate``
     - ``DASHBOARD_ON_MODULE_LIST_GENERATE``
     - ``WidgetTypeListEvent``
   * - ``mautic.dashboard_on_widget_form_generate``
     - ``DASHBOARD_ON_MODULE_FORM_GENERATE``
     - ``WidgetFormEvent``
   * - ``mautic.dashboard_on_widget_detail_pre_load``
     - ``DASHBOARD_ON_MODULE_DETAIL_PRE_LOAD``
     - ``PreLoadWidgetDetailEvent``
   * - ``mautic.dashboard_on_widget_detail_generate``
     - ``DASHBOARD_ON_MODULE_DETAIL_GENERATE``
     - ``GenerateWidgetDetailEvent``

Mautic previously dispatched ``WidgetDetailEvent`` under both detail event names. ``WidgetDetailEvent`` is now an abstract base class with two ``final`` subclasses, so each detail event has its own class:

* ``PreLoadWidgetDetailEvent`` renders a Widget preview without data.
* ``GenerateWidgetDetailEvent`` loads the Widget content with its data.

Your listener methods can keep the ``WidgetDetailEvent`` type hint, because both subclasses extend it. Only the subscription keys change:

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

PHP can't instantiate an abstract class, so code that creates a ``WidgetDetailEvent`` directly, such as a Plugin test, must create ``GenerateWidgetDetailEvent`` or ``PreLoadWidgetDetailEvent`` instead. ``WidgetDetailEventFactory`` replaces its ``create()`` method with ``createPreLoad()`` and ``createGenerate()``.

.. note::

   Since Mautic 8.0, Mautic dispatches the authentication content and Segment filtering events by class name - see :ref:`Mautic 8 class-name event dispatch <Mautic 8 class-name event dispatch>`. To inject HTML into the login UI, key ``getSubscribedEvents()`` on ``Mautic\UserBundle\Event\AuthenticationContentEvent::class``. To apply custom Segment filter logic, key it on ``Mautic\LeadBundle\Event\LeadListFilteringEvent::class``. The ``LeadEvents::LIST_FILTERS_ON_FILTERING`` constant remains defined, but a subscriber still keyed on it silently receives nothing. Mautic 8 removes the ``UserEvents`` class, so a subscriber that still references ``UserEvents::USER_AUTHENTICATION_CONTENT`` raises a class-not-found error.

.. note::

   The StatsBundle applies the :ref:`Mautic 8 class-name event dispatch <Mautic 8 class-name event dispatch>` change to the aggregate stat request event. Key ``getSubscribedEvents()`` on ``AggregateStatRequestEvent::class``, from the ``Mautic\StatsBundle\Event`` namespace. Mautic 8 removes the ``Mautic\StatsBundle\StatEvents`` class, so a subscriber that still references ``StatEvents::AGGREGATE_STAT_REQUEST`` raises a ``Class "Mautic\StatsBundle\StatEvents" not found`` error. A subscriber keyed on the raw ``mautic.aggregate_stat_request`` string silently receives nothing.

.. vale off

Removed event constants
=======================

.. vale on

Mautic 8 removed the string constants for the following events, which Mautic dispatches by the event object alone. A subscriber that still references one of these constants fails with ``Error: Undefined constant`` when PHP loads it. Key ``getSubscribedEvents()`` on the event class instead.

.. vale off

.. list-table::
   :header-rows: 1
   :widths: 50 50

   * - Removed constant
     - Subscription key
   * - ``ConfigEvents::CONFIG_PRE_SAVE``
     - ``Mautic\ConfigBundle\Event\ConfigPreSaveEvent``
   * - ``ConfigEvents::CONFIG_POST_SAVE``
     - ``Mautic\ConfigBundle\Event\ConfigPostSaveEvent``
   * - ``CampaignEvents::ON_CAMPAIGN_DELETE``
     - ``Mautic\CampaignBundle\Event\DeleteCampaign``
   * - ``CampaignEvents::CAMPAIGN_ON_BUILD``
     - ``Mautic\CampaignBundle\Event\CampaignBuilderEvent``
   * - ``CampaignEvents::CAMPAIGN_ON_TRIGGER``
     - ``Mautic\CampaignBundle\Event\CampaignTriggerEvent``
   * - ``CampaignEvents::ON_EVENT_EXECUTED``
     - ``Mautic\CampaignBundle\Event\ExecutedEvent``
   * - ``CampaignEvents::ON_EVENT_DELETE``
     - ``Mautic\CampaignBundle\Event\DeleteEvent``
   * - ``CampaignEvents::ON_EVENT_EXECUTED_BATCH``
     - ``Mautic\CampaignBundle\Event\ExecutedBatchEvent``
   * - ``CampaignEvents::ON_EVENT_SCHEDULED``
     - ``Mautic\CampaignBundle\Event\ScheduledEvent``
   * - ``CampaignEvents::ON_EVENT_SCHEDULED_BATCH``
     - ``Mautic\CampaignBundle\Event\ScheduledBatchEvent``
   * - ``CampaignEvents::ON_EVENT_FAILED``
     - ``Mautic\CampaignBundle\Event\FailedEvent``
   * - ``CampaignEvents::ON_EVENT_DECISION_EVALUATION_RESULTS``
     - ``Mautic\CampaignBundle\Event\DecisionResultsEvent``
   * - ``CampaignEvents::ON_CAMPAIGN_FAILURE_NOTIFY``
     - ``Mautic\CampaignBundle\Event\NotifyOfFailureEvent``
   * - ``CampaignEvents::ON_CAMPAIGN_UNPUBLISH_NOTIFY``
     - ``Mautic\CampaignBundle\Event\NotifyOfUnpublishEvent``
   * - ``PluginEvents::PLUGIN_ON_INTEGRATION_CONFIG_SAVE``
     - ``Mautic\PluginBundle\Event\PluginIntegrationEvent``
   * - ``PluginEvents::PLUGIN_ON_INTEGRATION_REQUEST``
     - ``Mautic\PluginBundle\Event\PluginIntegrationRequestEvent``
   * - ``PluginEvents::PLUGIN_ON_INTEGRATION_RESPONSE``
     - ``Mautic\PluginBundle\Event\PluginIntegrationResponseEvent``
   * - ``PluginEvents::PLUGIN_ON_INTEGRATION_AUTH_REDIRECT``
     - ``Mautic\PluginBundle\Event\PluginIntegrationAuthRedirectEvent``
   * - ``PluginEvents::PLUGIN_ON_INTEGRATION_GET_AUTH_CALLBACK_URL``
     - ``Mautic\PluginBundle\Event\PluginIntegrationAuthCallbackUrlEvent``
   * - ``PluginEvents::PLUGIN_ON_INTEGRATION_FORM_DISPLAY``
     - ``Mautic\PluginBundle\Event\PluginIntegrationFormDisplayEvent``
   * - ``PluginEvents::PLUGIN_ON_INTEGRATION_FORM_BUILD``
     - ``Mautic\PluginBundle\Event\PluginIntegrationFormBuildEvent``
   * - ``PluginEvents::ON_PLUGIN_UPDATE``
     - ``Mautic\PluginBundle\Event\PluginUpdateEvent``
   * - ``PluginEvents::ON_PLUGIN_INSTALL``
     - ``Mautic\PluginBundle\Event\PluginInstallEvent``
   * - ``PluginEvents::PLUGIN_IS_PUBLISHED_STATE_CHANGING``
     - ``Mautic\PluginBundle\Event\PluginIsPublishedEvent``
   * - ``DynamicContentEvents::ON_CONTACTS_FILTER_EVALUATE``
     - ``Mautic\DynamicContentBundle\Event\ContactFiltersEvaluateEvent``
   * - ``DoNotContactAddEvent::ADD_DONOT_CONTACT``
     - ``Mautic\LeadBundle\Event\DoNotContactAddEvent``
   * - ``DoNotContactRemoveEvent::REMOVE_DONOT_CONTACT``
     - ``Mautic\LeadBundle\Event\DoNotContactRemoveEvent``

.. vale on

The ``Mautic\ConfigBundle\ConfigEvents`` class no longer exists, so also remove any ``use Mautic\ConfigBundle\ConfigEvents;`` statement. Mautic 8 also removed these constants, which have no replacement event:

* ``DynamicContentEvents::CATEGORY_PRE_SAVE``, ``CATEGORY_POST_SAVE``, ``CATEGORY_PRE_DELETE``, and ``CATEGORY_POST_DELETE`` duplicated the Category save and delete constants with the same string values. To react when Mautic saves or deletes a Category, subscribe to the generic ``EntityPreSave``, ``EntityPostSave``, ``EntityPreDelete``, and ``EntityPostDelete`` events from the ``Mautic\CoreBundle\Event`` namespace, and return early when ``getEntity()`` doesn't return a ``Mautic\CategoryBundle\Entity\Category``.
* ``PluginEvents::ON_FORM_SUBMIT_ACTION_TRIGGERED`` had no dispatcher or listener.

These illustrative fragments show the change for the Plugin Integration request event. Before Mautic 8, the subscriber keys on the constant:

.. code-block:: php

    <?php

    use Mautic\PluginBundle\PluginEvents;

    public static function getSubscribedEvents(): array
    {
        return [
            PluginEvents::PLUGIN_ON_INTEGRATION_REQUEST => ['onRequest', 0],
        ];
    }

In Mautic 8, the subscriber keys on the event class:

.. code-block:: php

    <?php

    use Mautic\PluginBundle\Event\PluginIntegrationRequestEvent;

    public static function getSubscribedEvents(): array
    {
        return [
            PluginIntegrationRequestEvent::class => ['onRequest', 0],
        ];
    }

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

.. _leadbundle events dispatched by event class:

.. vale off

LeadBundle events dispatched by event class
*******************************************

.. vale on

Since Mautic 8, Mautic dispatches the LeadBundle events for Contacts, Companies, Segments, Custom Fields, Tag merges, import batches, and Contact exports by their event class instead of a ``LeadEvents`` string constant. Key ``getSubscribedEvents()`` on ``EventClass::class``. All the event classes below live in the ``Mautic\LeadBundle\Event`` namespace.

To react when Mautic saves or deletes a Contact, a Custom Field, a Segment, a Contact note, an import, a Tag, or a device, subscribe to the generic ``EntityPreSave``, ``EntityPostSave``, ``EntityPreDelete``, and ``EntityPostDelete`` events in the ``Mautic\CoreBundle\Event`` namespace, described in :ref:`Entity save and delete events <entity save and delete events>`. Return early when ``getEntity()`` doesn't return the entity your Plugin handles, such as a ``Mautic\LeadBundle\Entity\Lead``, a ``Mautic\LeadBundle\Entity\LeadField``, a ``Mautic\LeadBundle\Entity\LeadList``, a ``Mautic\LeadBundle\Entity\LeadNote``, or a ``Mautic\LeadBundle\Entity\Import``. Mautic also dispatches ``EntityPreSave`` and ``EntityPostSave`` when it creates a Contact to track a new visitor. Form Fields go through the same generic events, so a Custom Field listener receives them too.

Segments also have two dedicated events, ``ListPreUnpublishEvent`` and ``ListDeleteEvent``, which extend ``LeadListEvent``. Read the Segment from them with ``getList()``. Mautic dispatches ``ListPreUnpublishEvent`` before it turns off an active Segment. When a User deletes a Segment, Mautic dispatches ``EntityPreDelete``, marks the Segment as deleted, and then dispatches ``ListDeleteEvent``. Mautic dispatches ``EntityPostDelete`` for the Segment only when it removes the Segment from the database. That happens right after ``ListDeleteEvent``, or later when the ``mautic:segment:delete`` command runs if the ``delete_segment_in_background`` setting is on.

``LeadPreBatchSaveEvent`` and ``LeadPostBatchSaveEvent`` wrap the generic events for each Contact in the batch. Their ``getLeadsEvents()`` method returns those events, so read each Contact with ``getEntity()``.

Where several ``LeadEvents`` constants used to share one event class, each event now has its own subclass of that shared class. For example, ``LeadPreMergeEvent`` and ``LeadPostMergeEvent`` both extend ``LeadMergeEvent``. Listener methods that type-hint the former shared class keep working.

Mautic 8 keeps these ``LeadEvents`` constants because their string values remain the Webhook event type identifiers. Mautic no longer dispatches events under these names, so a subscriber still keyed on one of these constants silently stops receiving the event - no error, no log entry. Re-key it on the event class:

.. list-table::
   :header-rows: 1
   :widths: 50 50

   * - Kept ``LeadEvents`` constant
     - Event class to subscribe to
   * - ``LEAD_POINTS_CHANGE``
     - ``PointsChangeEvent``
   * - ``LEAD_COMPANY_CHANGE``
     - ``LeadChangeCompanyEvent``
   * - ``LEAD_LIST_CHANGE``
     - ``ListChangeEvent``
   * - ``COMPANY_POST_SAVE``
     - ``CompanyPostSaveEvent``
   * - ``COMPANY_POST_DELETE``
     - ``CompanyPostDeleteEvent``

Mautic also keeps ``LEAD_POST_SAVE`` and ``LEAD_POST_DELETE`` as Webhook event type identifiers. Mautic doesn't dispatch events under these names, so subscribe to the generic ``EntityPostSave`` and ``EntityPostDelete`` events for Contact saves and deletes.

Mautic 8 removes these ``LeadEvents`` constants. Code that still references one of them throws a PHP fatal error - ``Error: Undefined constant``. Subscribe to the event class instead:

.. list-table::
   :header-rows: 1
   :widths: 50 50

   * - Removed ``LeadEvents`` constant
     - Event class to subscribe to
   * - ``LEAD_PRE_MERGE``
     - ``LeadPreMergeEvent``
   * - ``LEAD_POST_MERGE``
     - ``LeadPostMergeEvent``
   * - ``LEAD_IDENTIFIED``
     - ``LeadIdentifiedEvent``
   * - ``LEAD_LIST_BATCH_CHANGE``
     - ``ListBatchChangeEvent``
   * - ``LEAD_PRE_BATCH_SAVE``
     - ``LeadPreBatchSaveEvent``
   * - ``LEAD_POST_BATCH_SAVE``
     - ``LeadPostBatchSaveEvent``
   * - ``CURRENT_LEAD_CHANGED``
     - ``LeadChangeEvent``
   * - ``LIST_PRE_UNPUBLISH``
     - ``ListPreUnpublishEvent``
   * - ``ON_LIST_DELETE``
     - ``ListDeleteEvent``
   * - ``IMPORT_BATCH_PROCESSED``
     - ``ImportBatchProcessedEvent``
   * - ``TAG_PRE_MERGE``
     - ``TagPreMergeEvent``
   * - ``TAG_POST_MERGE``
     - ``TagPostMergeEvent``
   * - ``COMPANY_PRE_SAVE``
     - ``CompanyPreSaveEvent``
   * - ``COMPANY_PRE_DELETE``
     - ``CompanyPreDeleteEvent``
   * - ``COMPANY_SOFT_DELETE``
     - ``CompanySoftDeleteEvent``
   * - ``COMPANY_PRE_MERGE``
     - ``CompanyPreMergeEvent``
   * - ``COMPANY_POST_MERGE``
     - ``CompanyPostMergeEvent``
   * - ``LIST_FILTERS_CHOICES_ON_GENERATE``
     - ``LeadListFiltersChoicesEvent``
   * - ``SEGMENT_DICTIONARY_ON_GENERATE``
     - ``SegmentDictionaryGenerationEvent``
   * - ``LIST_FILTERS_ON_FILTERING``
     - ``LeadListFilteringEvent``
   * - ``LIST_PRE_PROCESS_LIST``
     - ``ListPreProcessListEvent``
   * - ``ON_CLICKTHROUGH_IDENTIFICATION``
     - ``ContactIdentificationEvent``
   * - ``POST_CONTACT_EXPORT``
     - ``ContactExportEvent``
   * - ``POST_CONTACT_EXPORT_SCHEDULED``
     - ``ContactExportScheduledEvent``
   * - ``CONTACT_EXPORT_PREPARE_FILE``
     - ``ContactExportPrepareFileEvent``
   * - ``CONTACT_EXPORT_SEND_EMAIL``
     - ``ContactExportSendEmailEvent``
   * - ``POST_CONTACT_EXPORT_SEND_EMAIL``
     - ``ContactExportEmailSentEvent``

Mautic 8 also changes how these events behave for code that creates or reads them:

* Mautic 8 makes these former shared classes ``abstract``:

  * ``CompanyEvent``
  * ``CompanyMergeEvent``
  * ``ContactExportSchedulerEvent``
  * ``ImportEvent``
  * ``LeadListEvent``
  * ``LeadMergeEvent``
  * ``SaveBatchLeadsEvent``
  * ``TagMergeEvent``

  If your Plugin creates one of these events with ``new``, create the matching subclass from the preceding tables instead. ``LeadEvent`` and ``ListChangeEvent`` are no longer ``final``. Mautic dispatches ``ListChangeEvent`` directly, and ``LeadIdentifiedEvent`` extends ``LeadEvent``.

* The event Mautic dispatches before a save, delete, or merge and the event it dispatches afterward are now separate objects. A value that a listener sets on the earlier event isn't available to listeners of the later one.

For the full list of Mautic 8 changes, see :xref:`UPGRADE_GUIDE_8`.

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
