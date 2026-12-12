Points
######

.. vale off

.. note::

   The content for this page requires a major update. The legacy page contains outdated and potentially inaccurate information. You can still access it in the :xref:`legacy repository`.

   If you're interested in helping develop the new content for this page and others, consider joining the documentation efforts.

   Please read the :xref:`dev docs contributing guidelines` and :xref:`Contributing to Mautic’s documentation` to get started.

.. vale on

.. vale off

Point Actions
*************

.. vale on

In Mautic, custom Point Actions give a Contact `x` Points for doing a certain action.

To let Plugins register their custom Point Actions, Mautic dispatches a ``Mautic\PointBundle\Event\PointBuilderEvent`` object. Key your subscriber on ``PointBuilderEvent::class``, and register each Point Action with the ``addAction`` method as described below.

.. note::

   Mautic doesn't dispatch ``PointBuilderEvent`` under ``PointEvents::POINT_ON_BUILD`` or ``mautic.point_on_build``, so a subscriber keyed on either receives nothing.

.. php:namespace:: Mautic\PointBundle\Event
.. php:class:: PointBuilderEvent

  PointBuilderEvent class

  .. php:method:: public addAction(string $key, array $action)

      :param string $key: Unique key for the Action.
      :param array $action: :ref:`Action definition<components/points:Custom Point Action definition>`.

  .. php:method:: public getActions()

      :return: Array of registered Actions.
      :returntype: array

.. vale off

Registering a Custom Point Action
==================================

.. vale on

.. code-block:: php

    <?php

    declare(strict_types=1);

    namespace MauticPlugin\HelloWorldBundle\EventListener;

    use Mautic\PointBundle\Event\PointBuilderEvent;
    use MauticPlugin\HelloWorldBundle\Form\Type\PointActionsType;
    use Symfony\Component\EventDispatcher\EventSubscriberInterface;

    class PointSubscriber implements EventSubscriberInterface
    {
        public static function getSubscribedEvents(): array
        {
            return [
                PointBuilderEvent::class => ['onPointBuild', 0],
            ];
        }

        public function onPointBuild(PointBuilderEvent $event)
        {
            $action = [
                'group'    => 'helloworld.points.actions',
                'label'    => 'helloworld.points.actions.action',
                'callback' => [self::class, 'addPointTriggerCallback'],
                'formType' => PointActionsType::class,
            ];

            $event->addAction('helloworld.action', $action);
        }

        public static function addPointTriggerCallback(array $action, ?object $eventDetails): bool
        {
            // $eventDetails is the object passed to triggerAction(), or null.
            // .. Add logic to weigh the action.
        }
    }


In order for the custom Point Action to work, add something like the following in the code logic when the Contact executes the custom action:

.. code-block:: php
    
    <?php
    
    $this->getModel('point')->triggerAction('helloworld.action', $event->getHit());

This triggers the custom Point Action for the currently tracked Contact. If you need to perform the Point Action on another Contact you have to pass the Contact's object when invoking ``triggerAction``:

.. code-block:: php
    
    <?php
    
    $this->getModel('point')->triggerAction('helloworld.action', $event->getHit(), null, $someOtherLead);


.. vale off

Custom Point Action definition
==============================

.. vale on

.. list-table::
    :header-rows: 1

    * - Key
      - Required
      - Type
      - Description
    * - ``label``
      - REQUIRED
      - string
      - The language string for the option in the dropdown
    * - ``group``
      - REQUIRED
      - string
      - The language string for the group to list the action under in the dropdown
    * - ``formType``
      - OPTIONAL
      - string
      - The alias of a custom Form type used to set config options.
    * - ``formTypeOptions``
      - OPTIONAL
      - array[]
      - Array of options to include into the ``formType``’s $options argument
    * - ``formTypeCleanMasks``
      - OPTIONAL
      - array[]
      - Array of input masks to clean a values from ``formType``
    * - ``formTheme``
      - OPTIONAL
      - string
      - Theme to customize elements for ``formType``
    * - ``template``
      - OPTIONAL
      - string
      - View template used to render the ``formType``
    * - ``callback``
      - OPTIONAL
      - mixed
      - Static callback function used to validate the action. Return true to add the Points to the Contact.

.. vale off

Point Triggers
**************

.. vale on

A custom Point Trigger used to execute a specific action once a Contact reaches X number of Points.

To let Plugins register their custom Point Triggers, Mautic dispatches a ``Mautic\PointBundle\Event\TriggerBuilderEvent`` object. Key your subscriber on ``TriggerBuilderEvent::class``, and register each Point Trigger with the ``addEvent`` method as described below.

.. note::

   Mautic doesn't dispatch ``TriggerBuilderEvent`` under ``PointEvents::TRIGGER_ON_BUILD`` or ``mautic.trigger_on_build``, so a subscriber keyed on either receives nothing. When Mautic saves or deletes a Point Action or a Point Trigger, it dispatches the generic ``EntityPreSave``, ``EntityPostSave``, ``EntityPreDelete``, and ``EntityPostDelete`` events from the ``Mautic\CoreBundle\Event`` namespace. Return early when ``getEntity()`` doesn't return a ``Mautic\PointBundle\Entity\Point`` or ``Mautic\PointBundle\Entity\Trigger``.

.. php:class:: Mautic\PointBundle\Event\TriggerBuilderEvent

  .. php:method:: public function addEvent(string $key, array $action)

      :param string $key: Unique key for the Action.
      :param array $action: :ref:`Action definition<components/points:Custom Point Trigger definition>`.

  .. php:method:: public getEvents()

      :return: Array of registered Events.
      :returntype: array

.. vale off

Registering a Custom Point Trigger
===================================

.. vale on

.. code-block:: php

    <?php

    declare(strict_types=1);

    namespace MauticPlugin\HelloWorldBundle\EventListener;

    use Mautic\LeadBundle\Entity\Lead;
    use Mautic\PointBundle\Event\TriggerBuilderEvent;
    use MauticPlugin\HelloWorldBundle\Form\Type\TriggerChoiceType;
    use Symfony\Component\EventDispatcher\EventSubscriberInterface;

    class PointSubscriber implements EventSubscriberInterface
    {
        public static function getSubscribedEvents(): array
        {
            return [
                TriggerBuilderEvent::class => ['onTriggerBuild', 0],
            ];
        }

        public function onTriggerBuild(TriggerBuilderEvent $event)
        {
            $changeLists = [
                'group'    => 'mautic.campaign.point.trigger',
                'label'    => 'mautic.campaign.point.trigger.changecampaigns',
                'callback' => [self::class, 'updatePointsOnBuild'],
                'formType' => TriggerChoiceType::class,
            ];

            $event->addEvent('campaign.changecampaign', $changeLists);
        }

        public static function updatePointsOnBuild(array $config, Lead $lead): bool
        {
            // Add custom code to do some action.

            return true;
        }
    }

.. vale off

Custom Point Trigger definition
===============================

.. vale on

.. list-table::
    :header-rows: 1

    * - Key
      - Required
      - Type
      - Description
    * - ``label``
      - REQUIRED
      - string
      - The language string for the option in the dropdown
    * - ``group``
      - REQUIRED
      - string
      - The language string for the group to list the Trigger under in the dropdown
    * - ``formType``
      - OPTIONAL
      - string
      - The alias of a custom Form type used to set config options.
    * - ``formTypeOptions``
      - OPTIONAL
      - array[]
      - Array of options to include into the ``formType``'s $options argument
    * - ``formTypeCleanMasks``
      - OPTIONAL
      - array[]
      - Array of input masks to clean a values from ``formType``
    * - ``formTheme``
      - OPTIONAL
      - string
      - Theme to customize elements for ``formType``
    * - ``template``
      - OPTIONAL
      - string
      - View template used to render the ``formType``
    * - ``callback``
      - REQUIRED unless you set ``eventName``
      - mixed
      - Static callback function used to execute the custom action. Provide this or an ``eventName`` key. Mautic matches the callback's parameters by name and passes ``$event`` as the Trigger Event array, ``$lead`` as the Contact, and ``$config`` as the Trigger Event's properties. Any other parameter receives ``null``, so don't type-hint a parameter such as ``MauticFactory`` that isn't one of these. The callback returns ``true`` when the action succeeded.
    * - ``eventName``
      - REQUIRED unless you set ``callback``
      - string
      - Name of the event Mautic dispatches with a ``Mautic\PointBundle\Event\TriggerExecutedEvent`` to run the custom action. The listener must call ``setSucceded()`` or ``setFailed()`` on the event. If it calls neither, ``getResult()`` returns ``null``, Mautic treats the execution as failed, and it doesn't record the Trigger Event for the Contact.
