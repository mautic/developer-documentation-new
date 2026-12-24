Landing Pages
#############

.. vale off

.. note::

   The content for this page requires a major update. The legacy page contains outdated and potentially inaccurate information. You can still access it in the :xref:`legacy repository`.

   If you're interested in helping develop the new content for this page and others, consider joining the documentation efforts.

   Please read the :xref:`dev docs contributing guidelines` and :xref:`Contributing to Mautic’s documentation` to get started.

.. vale on

There are two ways to extend Landing Pages:

* Landing Page tokens used to insert Dynamic Content into a Landing Page
* A/B test winning criteria

Both use the ``Mautic\PageBundle\Event\PageBuilderEvent`` event, and the tokens example below also handles ``PageDisplayEvent``. Read more about :ref:`Plugins/event_listeners:Event listeners`.

.. note::

   Since Mautic 8, Mautic dispatches ``PageBuilderEvent`` and ``PageDisplayEvent`` by their class names, so key ``getSubscribedEvents()`` on ``PageBuilderEvent::class`` and ``PageDisplayEvent::class``. Mautic 8 removed the ``PAGE_ON_BUILD`` and ``PAGE_ON_DISPLAY`` constants from ``Mautic\PageBundle\PageEvents``, so a subscriber still keyed on either constant raises an undefined-constant error. A subscriber keyed on the raw ``mautic.page_on_build`` or ``mautic.page_on_display`` string receives nothing. For details, see :ref:`Mautic 8 class-name event dispatch <Mautic 8 class-name event dispatch>`.

.. vale off

Landing Page tokens
*******************

.. vale on

Landing Page tokens get handled exactly the same as :ref:`Email tokens<components/emails:Email tokens and A/B testing>`.

.. vale off

Page A/B test winner criteria
*****************************

Custom Landing Page A/B test winner criteria get handled exactly the same as :ref:`Email A/B testing`, except the ``callback`` function receives the following arguments:

* ``Mautic\PageBundle\Entity\Page $page``
* ``Mautic\PageBundle\Entity\Page $parent``

``$children`` is an ArrayCollection of Page entities as well.

.. vale on

Below is an example of both Landing Page Tokens and Landing Page A/B Test Winner Criteria.

.. code-block:: php

    <?php
    // plugins/HelloWorldBundle/EventListener/PageSubscriber.php

    declare(strict_types=1);

    namespace MauticPlugin\HelloWorldBundle\EventListener;

    use Mautic\CoreBundle\Helper\TemplatingHelper;
    use Mautic\PageBundle\Event\PageBuilderEvent;
    use Mautic\PageBundle\Event\PageDisplayEvent;
    use Symfony\Component\EventDispatcher\EventSubscriberInterface;

    class PageSubscriber implements EventSubscriberInterface
    {
        private TemplatingHelper $templating;

        public function __construct(TemplatingHelper $templating)
        {
            $this->templating = $templating;
        }

        static public function getSubscribedEvents()
        {
            return [
                PageBuilderEvent::class => ['onPageBuild', 0],
                PageDisplayEvent::class => ['onPageDisplay', 0],
            ];
        }

        /**
        * Register the tokens and a custom A/B test winner
        */
        public function onPageBuild(PageBuilderEvent $event)
        {
            // Add page token
            $event->addToken('{helloworld.token}', 'Helloworld token');

            // Add AB Test Winner Criteria
            $event->addAbTestWinnerCriteria(
                'helloworld.planetvisits',
                array(
                    // Label to group by
                    'group'    => 'plugin.helloworld.header',

                    // Label for this specific a/b test winning criteria
                    'label'    => 'plugin.helloworld.pagetokens.',

                    // Static callback function that will be used to determine the winner
                    'callback' => '\MauticPlugin\HelloWorldBundle\Helper\AbTestHelper::determinePlanetVisitWinner'
                )
            );
        }

        /**
        * Search and replace tokens with content
        */
        public function onPageDisplay(PageDisplayEvent $event)
        {
            // Get content
            $content = $event->getContent();

            // Search and replace tokens
            $content = str_replace(
                '{helloworld.token}',
                $this->templating->render('HelloWorldBundle:SubscribedEvents\PageToken:token.html.php');,
                $content
            );

            // Set updated content
            $event->setContent($content);
        }
    }

.. note::

   In Mautic 8.0, Mautic dispatches the ``PageDisplayEvent`` by its class name, so re-key ``getSubscribedEvents()`` on ``PageDisplayEvent::class``, as the preceding example shows. See :ref:`Mautic 8 class-name event dispatch <Mautic 8 class-name event dispatch>` for what breaks on the old key and why.

.. vale off

URL token replacement
*********************

.. vale on

When a Contact clicks a tracked link, Mautic's redirect handler can replace Contact field tokens in the target URL before redirecting. This allows personalized destination URLs based on Contact data.

The ``Mautic\PageBundle\Event\UrlTokenReplaceEvent`` event dispatches during the redirect process. Use it to customize or extend URL token replacement logic. By default, Mautic's built-in subscriber handles standard Contact field tokens like ``{contactfield=email}`` or ``{contactfield=firstname}``.

Mautic doesn't dispatch the event for a Contact who turned off tracking in the Preference Center. For that Contact, each Contact field token in the URL resolves to its default value. A token without a default resolves to an empty string. No Contact data goes to the destination site.

Use cases for this event include:

* Adding custom token types beyond Contact fields
* Transforming token values before URL insertion
* Implementing conditional token replacement based on Email context
* Logging or auditing token replacements

The event provides:

* ``getContent()`` - Returns the current URL string
* ``setContent(string $url)`` - Sets the modified URL
* ``getLead()`` - Returns the ``Mautic\LeadBundle\Entity\Lead`` Contact entity
* ``getEmailId()`` - Returns the Email ID if the redirect originated from an Email click, or ``null`` otherwise

.. code-block:: php

    <?php
    // plugins/HelloWorldBundle/EventListener/UrlTokenSubscriber.php

    declare(strict_types=1);

    namespace MauticPlugin\HelloWorldBundle\EventListener;

    use Mautic\LeadBundle\Helper\TokenHelper;
    use Mautic\PageBundle\Event\UrlTokenReplaceEvent;
    use Symfony\Component\EventDispatcher\EventSubscriberInterface;

    final class UrlTokenSubscriber implements EventSubscriberInterface
    {
        public static function getSubscribedEvents(): array
        {
            return [
                UrlTokenReplaceEvent::class => ['onUrlTokenReplace', 0],
            ];
        }

        public function onUrlTokenReplace(UrlTokenReplaceEvent $event): void
        {
            $url = $event->getContent();

            // Check if URL contains tokens using the public regex
            if (!preg_match(TokenHelper::REGEX, $url)) {
                return;
            }

            $contact = $event->getLead();
            $emailId = $event->getEmailId();

            // Implement custom token replacement logic
            // For example, replace a custom token with Contact data
            if (str_contains($url, '{custom_token}')) {
                $customValue = $this->getCustomValue($contact, $emailId);
                $url = str_replace('{custom_token}', urlencode($customValue), $url);
                $event->setContent($url);
            }
        }

        private function getCustomValue($contact, ?int $emailId): string
        {
            // Your custom logic here
            return 'custom_value';
        }
    }

.. note::

   The ``TokenHelper::REGEX`` constant provides the regular expression pattern for matching Contact field tokens. Use it to test whether a URL contains tokens before performing replacements.

.. vale off

Customizing Preference Center
*****************************

Preference Center lets Contacts manage their communication preferences. Since Mautic 7.2, you can customize the labels on Preference Center slot components using ``PageDisplayEvent``.

.. vale on

This lets you override default translated labels with custom text for branding, localization beyond built-in translations, or dynamic label generation based on context.

.. note::

   In Mautic 8.0, Mautic dispatches the ``PageDisplayEvent`` by its class name, so subscribers key ``getSubscribedEvents()`` on ``PageDisplayEvent::class``. See :ref:`Mautic 8 class-name event dispatch <Mautic 8 class-name event dispatch>` for what breaks on the old key and why.

Available slot parameters
=========================

Each Preference Center slot accepts label attributes that override the default translated text:

.. vale off

.. list-table::
   :header-rows: 1
   :widths: 25 25 50

   * - Slot
     - Attribute
     - Default translation key
   * - ``segmentlist``
     - ``label-text``
     - ``mautic.lead.form.list`` - **My segments**
   * - ``categorylist``
     - ``label-text``
     - ``mautic.lead.form.categories`` - **My categories**
   * - ``preferredchannel``
     - ``label-text``
     - ``mautic.lead.list.frequency.preferred.channel`` - **I prefer communication by**
   * - ``channelfrequency``
     - ``label-text``
     - ``mautic.lead.contact.me.label`` - **I want to receive %channel%**
   * - ``channelfrequency``
     - ``label-text1``
     - ``mautic.lead.list.frequency.number`` - **Do not contact more than**
   * - ``channelfrequency``
     - ``label-text2``
     - ``mautic.lead.list.frequency.times`` - **Messages each**
   * - ``channelfrequency``
     - ``label-text3``
     - ``mautic.lead.frequency.dates.label`` - **Pause from**
   * - ``channelfrequency``
     - ``label-text4``
     - ``mautic.lead.frequency.contact.end.date`` - **Pause to**
   * - ``saveprefsbutton``
     - ``btnText``
     - ``mautic.page.form.saveprefs`` - **Save preferences**

.. vale on

Example implementation
======================

Create an event subscriber that listens to ``PageDisplayEvent`` and modifies the slot parameters:

.. code-block:: php

    <?php
    // plugins/HelloWorldBundle/EventListener/PreferenceCenterSubscriber.php

    declare(strict_types=1);

    namespace MauticPlugin\HelloWorldBundle\EventListener;

    use Mautic\PageBundle\Event\PageDisplayEvent;
    use Symfony\Component\EventDispatcher\EventSubscriberInterface;

    class PreferenceCenterSubscriber implements EventSubscriberInterface
    {
        public static function getSubscribedEvents(): array
        {
            return [
                PageDisplayEvent::class => ['onPageDisplay', 100],
            ];
        }

        public function onPageDisplay(PageDisplayEvent $event): void
        {
            // Only modify Preference Center pages
            if (!$event->getPage()->getIsPreferenceCenter()) {
                return;
            }

            // Get current slot parameters
            $params = $event->getParams();

            // Customize segment list label
            $params['segmentlist']['label-text'] = 'Choose your mailing lists';

            // Customize category list label
            $params['categorylist']['label-text'] = 'Select your interests';

            // Customize preferred channel label
            $params['preferredchannel']['label-text'] = 'How would you like us to contact you?';

            // Customize channel frequency labels
            $params['channelfrequency']['label-text'] = 'I want to receive emails';
            $params['channelfrequency']['label-text1'] = 'Limit messages to';
            $params['channelfrequency']['label-text2'] = 'per';
            $params['channelfrequency']['label-text3'] = 'Pause starting';
            $params['channelfrequency']['label-text4'] = 'Pause ending';

            // Customize save button text
            $params['saveprefsbutton']['btnText'] = 'Update my preferences';

            // Apply the modified parameters
            $event->setParams($params);
        }
    }

Mautic autowires and registers event subscribers automatically, so you don't need to configure the service manually.

.. vale off

Landing Page lifecycle events
*****************************

.. vale on

.. vale off

Mautic dispatches events at key points in a Landing Page's lifecycle. Plugins can use these events to react to or modify behavior when a User creates, updates, deletes, or changes the **Available for use** status of a Landing Page.

.. vale on

.. vale off

Toggle 'Available for use' event
================================

.. vale on

Mautic dispatches the generic ``Mautic\CoreBundle\Event\EntityTogglePublishEvent`` event when a User toggles the **Available for use** status of a Landing Page. Mautic changes the status on the entity first, then dispatches the event before it saves the change to the database. Plugins can use this event to run custom logic before Mautic saves the new status.

Mautic dispatches the same event for every entity whose status a User toggles, so verify the entity type in your listener. Call ``getEntity()`` on the event to get the entity. For a Landing Page, ``isPublished()`` returns the new **Available for use** status.

.. code-block:: PHP

    <?php
    // plugins/HelloWorldBundle/EventListener/PageLifecycleSubscriber.php

    declare(strict_types=1);

    namespace MauticPlugin\HelloWorldBundle\EventListener;

    use Mautic\CoreBundle\Event\EntityTogglePublishEvent;
    use Mautic\PageBundle\Entity\Page;
    use Symfony\Component\EventDispatcher\EventSubscriberInterface;

    final class PageLifecycleSubscriber implements EventSubscriberInterface
    {
        public static function getSubscribedEvents(): array
        {
            return [
                EntityTogglePublishEvent::class => ['onPageTogglePublish', 0],
            ];
        }

        public function onPageTogglePublish(EntityTogglePublishEvent $event): void
        {
            $page = $event->getEntity();

            if (!$page instanceof Page) {
                return;
            }

            // New status, not yet saved to the database
            $isPublished = $page->isPublished();

            // Perform custom logic before Mautic saves the change
            // For example, notify an external service or invalidate a cache
        }
    }
