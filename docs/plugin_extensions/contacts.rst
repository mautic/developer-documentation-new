Contacts
########

.. vale off

.. note::

   The content for this page requires a major update. The legacy page contains outdated and potentially inaccurate information. You can still access it in the :xref:`legacy repository`.

   If you're interested in helping develop the new content for this page and others, consider joining the documentation efforts.

   Please read the :xref:`dev docs contributing guidelines` and :xref:`Contributing to Mautic’s documentation` to get started.

.. vale on

There's several ways to extend Contacts in Mautic.
One of them is to show custom events in a Contact's event timeline - this document shows you how.

.. vale off

.. note:: In Mautic 1.4, Leads got renamed to Contacts. However, much of the code still refers to Contacts as Leads. 

Creating Contacts
*****************

.. vale on

To create a new Contact, use the ``\Mautic\LeadBundle\Entity\Lead`` entity. Review the code sample.

.. code-block:: php

  <?php
  // plugins/HelloWorldBundle/Services/ContactService.php

  declare(strict_types=1);

  namespace MauticPlugin\HelloWorldBundle\Services;

  use Mautic\CoreBundle\Helper\IpLookupHelper;
  use Mautic\LeadBundle\Entity\Lead;
  use Mautic\LeadBundle\Entity\LeadRepository;
  use Mautic\LeadBundle\Model\FieldModel;
  use Mautic\LeadBundle\Model\LeadModel;
  use Mautic\LeadBundle\Tracker\ContactTracker;

  class ContactService
  {
      protected LeadModel $leadModel;
      protected ContactTracker $contactTracker;
      protected IpLookupHelper $ipLookupHelper;
      protected FieldModel $fieldModel;
      protected LeadRepository $leadRepository;

      public function __construct(
          LeadModel $leadModel,
          ContactTracker $contactTracker,
          IpLookupHelper $ipLookupHelper,
          FieldModel $fieldModel,
          LeadRepository $leadRepository
      ) {
          $this->leadModel      = $leadModel;
          $this->contactTracker = $contactTracker;
          $this->ipLookupHelper = $ipLookupHelper;
          $this->fieldModel     = $fieldModel;
          $this->leadRepository = $leadRepository;
      }

      public function createLead()
      {
          // Currently tracked Contact based on cookies
          $lead = $this->contactTracker->getContact();
          $leadId = $lead->getId();

          // OR generate a completely new Contact with
          $lead = new Lead();
          $lead->setNewlyCreated(true);
          $leadId = null;

          // IP address of the request
          $ipAddress = $this->ipLookupHelper->getIpAddress();

          // Updated/new fields
          $leadFields = array(
              'firstname' => 'Bob',
              //...
          );

          // Optionally check for identifier fields to determine if the Contact is unique
          $uniqueLeadFields    = $this->fieldModel->getUniqueIdentiferFields();
          $uniqueLeadFieldData = array();

          // Check if unique identifier fields are included
          $inList = array_intersect_key($leadFields, $uniqueLeadFields);
          foreach ($inList as $k => $v) {
              if (empty($query[$k])) {
                  unset($inList[$k]);
              }

              if (array_key_exists($k, $uniqueLeadFields)) {
                  $uniqueLeadFieldData[$k] = $v;
              }
          }

          // If there are unique identifier fields, check for existing Contacts based on Contact data
          if (count($inList) && count($uniqueLeadFieldData)) {
              $existingLeads = $this->leadRepository->getLeadsByUniqueFields(
                  $uniqueLeadFieldData,
                  $leadId // If a currently tracked Contact, ignore this ID when searching for duplicates
              );
              if (!empty($existingLeads)) {
                  // Existing found so merge the two Contacts
                  $lead = $this->leadModel->mergeLeads($lead, $existingLeads[0]);
              }

              // Get the Contact's currently associated IPs
              $leadIpAddresses = $lead->getIpAddresses();

              // If the IP is not already associated, do so (the addIpAddress will automatically handle ignoring
              // the IP if it is set to be ignored in the Configuration)
              if (!$leadIpAddresses->contains($ipAddress)) {
                  $lead->addIpAddress($ipAddress);
              }
          }

          // Set the Contact's data
          $this->leadModel->setFieldValues($lead, $leadFields);

          // Save the entity
          $this->leadModel->saveEntity($lead);
      }
  }

Customizing a Contact's primary identifier
******************************************

Mautic shows a Contact's primary identifier wherever it needs a display name for the Contact, such as the Contacts list. ``Lead::getPrimaryIdentifier()`` checks these sources in order and returns the first one that has a value:

#. ``name`` - the Contact's first and last name
#. ``company`` - the value of the Contact's Company field
#. ``email`` - the Contact's Email address
#. ``social`` - the Contact's first social media identity
#. ``ip`` - the Contact's first IP address

If none of them has a value, Mautic shows the Contact as anonymous.

To change this order, or to show a Custom Field value instead, call ``setPrimaryIdentifierOrder()`` on the ``Lead`` entity. The method accepts an array that can contain any of the built-in keys in the preceding list and any Contact Custom Field alias. Mautic skips a Custom Field when its value is empty or isn't a string or number, such as a multiselect value, and also skips aliases that don't match a field.

The order applies to each ``Lead`` instance separately, so set it every time Doctrine loads a Contact. The following example registers a Doctrine ``postLoad`` entity listener that shows the ``customer_number`` Custom Field first and prefers the Email address over the Company name.

.. code-block:: php

  <?php
  // plugins/HelloWorldBundle/EventListener/ContactPrimaryIdentifierListener.php

  declare(strict_types=1);

  namespace MauticPlugin\HelloWorldBundle\EventListener;

  use Doctrine\Bundle\DoctrineBundle\Attribute\AsEntityListener;
  use Doctrine\ORM\Events;
  use Mautic\LeadBundle\Entity\Lead;

  #[AsEntityListener(event: Events::postLoad, entity: Lead::class)]
  final class ContactPrimaryIdentifierListener
  {
      public function postLoad(Lead $contact): void
      {
          // Built-in keys and Custom Field aliases, in priority order
          $contact->setPrimaryIdentifierOrder(['customer_number', 'name', 'email', 'company', 'social', 'ip']);
      }
  }

The ``AsEntityListener`` attribute registers the listener when your Plugin's services are autoconfigured. See :ref:`Autowiring <Plugins/Autowiring:Autowiring>` for the ``services.php`` setup.

Contact tracking
****************

Contacts get tracked by two cookies. The first cookie registers the ID of the Contact that's tracked by Mautic.
The second is to track the Contact's activity for the current session. This defaults to 30 minutes and resets during each Contact interaction.
  
``mautic_session_id`` holds the value of the Contact's current session ID.  That value is then name of the cookie that holds the Contact's ID. 

Review the sample code on how to obtain the currently tracked Contact.

.. note:: As of Mautic 2.2.0, a cookie is also placed on any domain with mtc.js embedded. Ensure that Mautic's CORS settings allow the domain. This contains the ID of the currently tracked Contact.

.. code-block:: PHP

  <?php
  // plugins/HelloWorldBundle/Services/ContactTrackingService.php

  declare(strict_types=1);

  namespace MauticPlugin\HelloWorldBundle\Services;

  use Mautic\LeadBundle\Entity\Lead;
  use Mautic\LeadBundle\Tracker\ContactTracker;

  class ContactTrackingService
  {
      protected ContactTracker $contactTracker;

      public function __construct(ContactTracker $contactTracker) {
          $this->contactTracker = $contactTracker;
      }

      public function track() {
          $currentContact = $this->contactTracker->getContact();

          // To obtain the tracking ID, use getTrackingId();
          $trackingId = $this->contactTracker->getTrackingId();

          // Set the currently tracked Contact and generate tracking cookies
          $lead = new Lead();
          // ...
          $this->contactTracker->setTrackedContact($lead);

          // Set a Contact for system use purposes (i.e. events that use getCurrentLead()) but without generating tracking cookies
          $this->contactTracker->setSystemContact($lead);
      }
  }

Skipping 'last active' logging
==============================

.. vale off

When Mautic tracks a Contact, it automatically updates the Contact's 'last active' timestamp. You may want to prevent this update in several scenarios, such as when automated processes access pages or when you don't want tracking pixel loads to count as real User activity.

.. vale on

To skip the 'last active' logging, subscribe to the ``LeadGetCurrentEvent`` and call ``skipContactLastActiveLogged()`` when your conditions apply.

.. code-block:: PHP

  <?php
  // plugins/HelloWorldBundle/EventListener/ContactTrackingSubscriber.php

  declare(strict_types=1);

  namespace MauticPlugin\HelloWorldBundle\EventListener;

  use Mautic\LeadBundle\Event\LeadGetCurrentEvent;
  use Symfony\Component\EventDispatcher\EventSubscriberInterface;

  final class ContactTrackingSubscriber implements EventSubscriberInterface
  {
      public static function getSubscribedEvents(): array
      {
          return [
              LeadGetCurrentEvent::class => 'onLeadGetCurrent',
          ];
      }

      public function onLeadGetCurrent(LeadGetCurrentEvent $event): void
      {
          $request = $event->getRequest();

          if (null === $request) {
              return;
          }

          // Skip last active logging for requests with a specific header
          if ($request->headers->has('X-Automated-Request')) {
              $event->skipContactLastActiveLogged();
          }
      }
  }

The ``LeadGetCurrentEvent`` provides the following methods:

.. vale off

.. list-table::
   :header-rows: 1

   * - Method
     - Description
   * - ``getRequest()``
     - Returns the current HTTP request, or ``null`` if not available.
   * - ``getContact()``
     - Returns the Contact that a previous listener set, or ``null``.
   * - ``setContact(?Lead $contact)``
     - Sets the Contact to use for tracking.
   * - ``skipContactLastActiveLogged()``
     - Prevents Mautic from updating the Contact's 'last active' timestamp.
   * - ``isSkipContactLastActiveLogged()``
     - Returns whether to skip the 'last active' logging.

.. vale on

Reacting to a Contact's tracking choice
=======================================

A Contact can turn off tracking in the Preference Center. After Mautic stores a Contact's tracking choice, it dispatches ``TrackingPreferenceChangeEvent``. Subscribe to it when your Plugin or consent Integration needs to act on the choice, for example to sync it to an external consent platform.

Mautic dispatches the event when a Contact changes their choice in the Preference Center. It also dispatches it when it turns tracking off for a merged Contact because the other Contact had turned it off. Mautic itself subscribes to the event to stop recognizing a Contact who turns off tracking. It expires the Contact's tracking cookies and removes the tracking ID from each of the Contact's devices.

Mautic stores the choice before it dispatches the event, so an exception in a listener doesn't undo the choice. Mautic catches the exception and logs it. Listeners that haven't run yet don't receive the event. If Mautic's own listener didn't remove a device's tracking ID, Mautic removes it the first time a browser sends it.

.. code-block:: PHP

  <?php
  // plugins/HelloWorldBundle/EventListener/TrackingPreferenceSubscriber.php

  declare(strict_types=1);

  namespace MauticPlugin\HelloWorldBundle\EventListener;

  use Mautic\LeadBundle\Entity\TrackingPreference;
  use Mautic\LeadBundle\Event\TrackingPreferenceChangeEvent;
  use Symfony\Component\EventDispatcher\EventSubscriberInterface;

  final class TrackingPreferenceSubscriber implements EventSubscriberInterface
  {
      public static function getSubscribedEvents(): array
      {
          return [
              TrackingPreferenceChangeEvent::class => ['onTrackingPreferenceChange', 0],
          ];
      }

      public function onTrackingPreferenceChange(TrackingPreferenceChangeEvent $event): void
      {
          if (TrackingPreference::PURPOSE_ACTIVITY !== $event->getPurpose()) {
              return;
          }

          $contact = $event->getContact();

          if ($event->isAllowed()) {
              // The Contact turned tracking on
          } else {
              // The Contact turned tracking off
          }
      }
  }

Mautic dispatches the event by its class name, so subscribe with ``TrackingPreferenceChangeEvent::class``. The event provides the following methods:

.. vale off

.. list-table::
   :header-rows: 1

   * - Method
     - Description
   * - ``getContact()``
     - Returns the Contact whose choice Mautic stored.
   * - ``getPurpose()``
     - Returns the tracking purpose the choice applies to. ``TrackingPreference::PURPOSE_ACTIVITY`` - ``activity`` - covers recording the Contact's activity on their profile.
   * - ``isAllowed()``
     - Returns ``true`` if the Contact allows tracking for the purpose, or ``false`` if they turned it off.
   * - ``getSource()``
     - Returns where the choice came from, or ``null``. ``TrackingPreference::SOURCE_PREFERENCE_CENTRE`` - ``preference_centre`` - for the Preference Center, and ``TrackingPreference::SOURCE_CONTACT_MERGE`` - ``contact_merge`` - for a Contact merge.

.. vale on

Contact timeline/history
************************

To inject events into a Contact's timeline, create an event listener that subscribes to the ``LeadTimelineEvent`` event. The identifier you key the listener on depends on your Mautic version, as the note below explains.
Using this event, the Plugin can inject unique items into the timeline and also into the engagements graph on each page.

.. note::

   Before Mautic 8, key your listener on the ``LeadEvents::TIMELINE_ON_GENERATE`` constant. Starting in Mautic 8, key it on the event class, ``LeadTimelineEvent::class``. See :ref:`Mautic 8 class-name event dispatch <Mautic 8 class-name event dispatch>` for why the identifier changed and what breaks if a listener stays keyed on the old constant.

.. note:: Before using this event listener, you'll need to ensure that you store your custom events in a custom database table. See :ref:`components/contacts:Generating timeline events from your own custom events` below for more details.

The event listener receives a ``Mautic\LeadBundle\Event\LeadTimelineEvent`` object. You can find the commonly used methods below the code example.

.. code-block:: PHP

    <?php
    // plugins/HelloWorldBundle/EventListener/LeadSubscriber.php

    declare(strict_types=1);

    namespace MauticPlugin\HelloWorldBundle\EventListener;

    use Doctrine\ORM\EntityManager;
    use Mautic\LeadBundle\Event\LeadTimelineEvent;
    use MauticPlugin\HelloWorldBundle\Entity\WorldRepository;
    use Symfony\Component\EventDispatcher\EventSubscriberInterface;
    use Symfony\Component\Routing\RouterInterface;
    use Symfony\Contracts\Translation\TranslatorInterface;

    final class LeadSubscriber implements EventSubscriberInterface
    {
        private TranslatorInterface $translator;
        private EntityManager $em;
        private RouterInterface $router;

        public function __construct(TranslatorInterface $translator, EntityManager $em, RouterInterface $router)
        {
            $this->translator = $translator;
            $this->em         = $em;
            $this->router     = $router;
        }

        public static function getSubscribedEvents(): array
        {
            return [
                LeadTimelineEvent::class => ['onTimelineGenerate', 0]
            ];
        }

        public function onTimelineGenerate(LeadTimelineEvent $event): void
        {
            // Add this event to the list of available events which generates the event type filters
            $eventTypeKey  = 'visited.worlds';
            $eventTypeName = $this->translator->trans('mautic.hello.world.visited_worlds');
            $event->addEventType($eventTypeKey, $eventTypeName);

            // Determine if this event has been filtered out
            if (!$event->isApplicable($eventTypeKey)) {
                return;
            }

            /** @var WorldRepository */
            $repository = $this->em->getRepository(WorldRepository::class);

            // $event->getQueryOptions() provide timeline filters, etc.
            // This method should use DBAL to obtain the events to be injected into the timeline based on pagination
            // but also should query for a total number of events and return an array of ['total' => $x, 'results' => []].
            // There is a TimelineTrait to assist with this. See repository example.
            // getLeadId() returns null when the timeline covers more than one Contact.
            $stats = $repository->getTimelineStats($event->getLeadId(), $event->getQueryOptions());

            // If isEngagementCount(), this event should only inject $stats into addToCounter() to append to data to generate
            // the engagements graph. Not all events are engagements if they are just informational so it could be that this
            // line should only be used when `!$event->isEngagementCount()`. Using TimelineTrait will determine the appropriate
            // return value based on the data included in getQueryOptions() if used in the stats method above.
            $event->addToCounter($eventTypeKey, $stats);

            if (!$event->isEngagementCount()) {
                // Add the events to the event array
                foreach ($stats['results'] as $stat) {
                    if ($stat['dateSent']) {
                        $event->addEvent(
                            [
                                // Event key type
                                'event'           => $eventTypeKey,
                                // Event name/label - can be a string or an array as below to convert to a link
                                'eventLabel'      => [
                                    'label' => $stat['name'],
                                    'href'  => $this->router->generate(
                                        'mautic_dynamicContent_action',
                                        ['objectId' => $stat['dynamic_content_id'], 'objectAction' => 'view']
                                    )
                                ],
                                // Translated string displayed in the Event Type column
                                'eventType'       => $eventTypeName,
                                // \DateTime object for the timestamp column
                                'timestamp'       => $stat['dateSent'],
                                // Optional details passed through to the contentTemplate
                                'extra'           => [
                                    'stat' => $stat,
                                    'type' => 'sent'
                                ],
                                // Optional template to customize the details of the event in the timeline
                                'contentTemplate' => 'MauticDynamicContentBundle:SubscribedEvents\Timeline:index.html.php',
                                // Font Awesome class to display as the icon
                                'icon'            => 'fa-envelope',
                                // ID of the Contact the event belongs to
                                'contactId'       => $stat['lead_id']
                            ]
                        );
                    }
                }
            }
        }
    }

.. list-table::
    :header-rows: 1

    * - Method
      - Description
    * - ``isApplicable()``
      - Determines if this event is applicable and not filtered out.
    * - ``addEventType()``
      - Required - Add this event to the list of available events.
    * - ``getLead()``
      - Get the Contact entity, or ``null`` when the timeline covers more than one Contact.
    * - ``getLeadIds()``
      - Get the Contact IDs from the ``leadIds`` filter, or an empty array if the filter isn't set.
    * - ``getQueryOptions()``
      - Used to get pagination, filters, etc needed to generate an appropriate query.
    * - ``addToCounter()``
      - Used to add total number of events across all Landing Pages to the counters. This also generates the numbers for the engagements graph.
    * - ``addEvent()``
      - Required - Injects an event into the timeline. Accepts an array with the keys defined as below. 

.. list-table::
    :header-rows: 1

    * - Key
      - Required
      - Type
      - Description
    * - ``event``
      - Required
      - string
      - The key for this event. Eg. world.visited
    * - ``eventType``
      - Required
      - string
      - The translated string representing this event type. Eg. Worlds visited
    * - ``timestamp``
      - Required
      - \DateTime
      - DateTime object when this event took place
    * - ``eventLabel``
      - Optional
      - string/array
      - The translated string to display in the event name. Examples include names of items, Landing Page titles, etc. This can also be an array of ['label' => '', 'href' => ''] to have the entry converted to a link. This defaults to ``eventType`` if not defined.
    * - ``extra``
      - Optional
      - array
      - Anything you want to pass through to the content template to generate the details view for this event
    * - ``contentTemplate``
      - Optional
      - string
      - Template you want to use to generate the details view for this event. Eg. ``HelloBundle:SubscribedEvents\Timeline:index.html.php``
    * - ``icon``
      - Optional
      - Font Awesome class
      - 
    * - ``contactId``
      - Optional
      - int
      - ID of the Contact the event belongs to. When ``getLeadIds()`` returns IDs, Mautic drops events without a matching ``contactId``.

Generating timeline events from your own custom events
******************************************************

You're responsible for creating your own events and storing them in appropriate database tables.
From there, you can turn them into timeline events so they show up on the Contact's detail screen.
To make this process a bit easier, the ``Mautic\LeadBundle\Entity\TimelineTrait`` trait is available.

.. code-block:: PHP

    <?php
    // plugins/HelloWorldBundle/Entity/WorldRepository.php

    declare(strict_types=1);

    namespace MauticPlugin\HelloWorldBundle\Entity;

    use Mautic\CoreBundle\Entity\CommonRepository;
    use Mautic\LeadBundle\Entity\TimelineTrait;

    /**
    * @extends CommonRepository<World>
    */
    class WorldRepository extends CommonRepository
    {
        use TimelineTrait;

        /**
        * @param array<string,string> $options
        * @return array<string,mixed>
        */
        public function getTimelineStats(?int $leadId, array $options = []): array
        {
            $query = $this->getEntityManager()->getConnection()->createQueryBuilder();

            $query->select('w.id, w.lead_id, w.name, w.visited_count, w.date_visited, w.visit_details')
                ->from(MAUTIC_TABLE_PREFIX . 'world_visits', 'w');

            if ($leadId) {
                $query->where($query->expr()->eq('w.lead_id', $leadId));
            }

            if (isset($options['search']) && $options['search']) {
                $query->andWhere(
                    $query->expr()->like('w.name', $query->expr()->literal('%' . $options['search'] . '%'))
                );
            }

            return $this->getTimelineResults($query, $options, 'w.name', 'w.date_visited', ['visit_details'], ['date_visited']);
        }
    }


To leverage this, accept the array from ``$event->getQueryOptions()`` in the repository method. Create a DBAL QueryBuilder object (``$this->getEntityManager()->getConnection()->createQueryBuilder()``) and define the basics of the array, including filtering by lead id and search filter. Then pass the QueryBuilder object to the ``getTimelineResults()`` method along with the following arguments:

.. list-table::
    :header-rows: 1

    * - Key
      - Required
      - Type
      - Description
    * - ``$query``
      - Required
      - QueryBuilder
      - Database Abstraction Layer QueryBuilder object defining basics of the query.
    * - ``$options``
      - Required
      - array
      - Array generated and passed into method by ``$event->getQueryOptions()`` in the event listener above
    * - ``$eventNameColumn``
      - Required
      - string
      - Name of the column with table prefix that should to use when sorting by event name
    * - ``$timestampColumn``
      - Required
      - string
      - Name of the column with table prefix that should to use when sorting by timestamp
    * - ``$serializedColumns``
      - Optional
      - array
      - When using the Database Abstraction Layer, arrays won't be auto-unserialized by Doctrine. Define the columns here, as returned by the query results, to auto-unserialize.
    * - ``$dateTimeColumns``
      - Optional
      - array
      - When using the Database Abstraction Layer, ``datetime`` columns won't be auto converted to \DateTime objects by Doctrine. Define the columns here, as returned by the query results, to auto do so.
    * - ``$resultsParserCallback``
      - Optional
      - callback
      - Callback to custom parse a result. This is optional and mainly used to handle a column result when all results are already looped over for ``$serializedColumns`` and ``$dateTimeColumns``.
    * - ``$secondaryOrdering``
      - Optional
      - string
      - Name of the column to use as a secondary sort when events share a timestamp.
    * - ``$leadIdColumn``
      - Optional
      - string
      - Column with table prefix that holds the Contact ID, used for the ``leadIds`` filter. Defaults to the ``lead_id`` column of the ``$timestampColumn`` table.
