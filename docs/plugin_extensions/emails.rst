Emails
######

There are multiple ways to extend the way Mautic works with Emails. This document describes the following options for extending Mautic's Email capabilities:

* Email tokens
* Email settings
* Custom search commands
* A/B testing
* Monitored inbox Integration
* Email transport or Email providers
* Email stat helpers

.. vale off

.. note::
    
   Extending generally works by hooking into events using event listeners or subscribers. Read more about them in the :doc:`listeners and subscribers</plugins/event_listeners>` section.

.. vale on

Email tokens
************

Email tokens are placeholders that you can insert into an Email. Dynamically generated content replaces these tokens once Mautic sends the Email or the User views it in the browser.

Email token capabilities consist of two parts:

* Registering custom tokens
* Rendering custom tokens

Registering custom tokens in builders
=====================================

Registering tokens uses the ``Mautic\EmailBundle\Event\EmailOnBuildEvent`` event. Since Mautic 8.0, Mautic dispatches this event by class name, so subscribers key on ``EmailOnBuildEvent::class``. Mautic dispatches it before displaying the Email builder form, so subscribers can add tokens before the form displays.

An event listener receives the ``Mautic\EmailBundle\Event\EmailOnBuildEvent``.
Use its ``$event->addToken($token, $htmlContent)`` to add your token.

.. note::

   You can either hard-code your tokens' textual description in ``$htmlContent`` or use a translatable string.

Rendering custom tokens
=======================

To render custom tokens, key on the ``Mautic\EmailBundle\Event\EmailSendEvent`` event - ``EmailSendEvent::class`` - when Mautic sends the Email, or the ``Mautic\EmailBundle\Event\EmailDisplayEvent`` event - ``EmailDisplayEvent::class`` - when the Email displays in a browser, for example, when the Contact clicks the ``{webview_url}`` link.

The send path receives a ``Mautic\EmailBundle\Event\EmailSendEvent``. The display path receives a ``Mautic\EmailBundle\Event\EmailDisplayEvent``, a subclass of ``EmailSendEvent`` that exposes the same ``addToken()``, ``getContent()``, and ``setContent()`` API. These are now separate classes, keyed separately: a listener keyed only on ``EmailSendEvent::class`` doesn't receive ``EmailDisplayEvent``, so a handler serving both paths must register under both keys. Replace a custom token using the event's ``$event->addToken($token, $contentToReplaceToken)``.

.. note::

   Since Mautic 8.0, the build, send, and display events dispatch by class name - see :ref:`Mautic 8 class-name event dispatch <Mautic 8 class-name event dispatch>`. Key ``getSubscribedEvents()`` on ``EmailOnBuildEvent::class``, ``EmailSendEvent::class``, or ``EmailDisplayEvent::class``.

   The EmailBundle is an exception to the general rule that constants remain defined. Mautic renamed ``EmailBuilderEvent`` to ``EmailOnBuildEvent`` and removed the ``EMAIL_ON_BUILD`` and ``EMAIL_ON_DISPLAY`` constants, so code that still references ``EmailEvents::EMAIL_ON_BUILD`` or ``EmailEvents::EMAIL_ON_DISPLAY`` throws a PHP fatal error - 'Error: Undefined constant'. The ``EMAIL_ON_SEND`` constant remains, but Mautic no longer dispatches by it, so a subscriber keyed on ``EmailEvents::EMAIL_ON_SEND`` silently stops firing - key on ``EmailSendEvent::class`` instead.

Basic token replacement
=======================

.. code-block:: PHP

    <?php
    
    // plugins/HelloWorldBundle/EventListener/EmailSubscriber.php
    class EmailSubscriber implements EventSubscriberInterface
    {
    
      public static function getSubscribedEvents(): array
      {
        return [
          EmailOnBuildEvent::class => ['onEmailBuild', 0],
          EmailSendEvent::class => ['onEmailGenerate', 0],
          EmailDisplayEvent::class => ['onEmailGenerate', 0],
        ];
      }

      public function onEmailBuild(EmailOnBuildEvent $event): void
      {
        $event->addToken('{my_custom_token}', 'My Custom Token');
      }
    
      public function onEmailGenerate(EmailSendEvent $event): void
      {
        $event->addToken('{my_custom_token}', 'Hello <b>World!</b>');
      }
    }

.. note::

   For more complex replacements, use the event's ``$event->getContent()`` and ``$event->setContent()`` methods.

Forwarded copies
================

Recipients can pass an Email on through the ``{forward_url}`` or ``{forward_text}`` token, which links to a copy of the Email that's the same for everyone. Only Emails that contain one of these tokens have a copy. When someone opens the copy, Mautic dispatches ``EmailDisplayEvent`` with no Contact, so ``$event->getLead()`` returns ``null``, and ``$event->isForwardedCopy()`` returns ``true``. Whoever opens the copy isn't the original recipient. Don't render anything that acts on or identifies a Contact, such as personal links or tracking URLs. Mautic's own subscribers already leave the unsubscribe, resubscribe, and Do Not Contact links out of the copy. They also leave out the Contact Owner tokens, the Integration object tokens, and the Contact's data.

.. code-block:: PHP

    <?php

    public function onEmailGenerate(EmailSendEvent $event): void
    {
        if ($event->isForwardedCopy()) {
            $event->addToken('{my_custom_token}', '');

            return;
        }

        $event->addToken('{my_custom_token}', 'Hello <b>World!</b>');
    }

Email settings
**************

Every Email carries a ``settings`` JSON column that stores per-Email configuration as a flexible key-value structure. Use it to attach your own configuration to an Email without adding a dedicated database column, getter, and setter for each new option.

Read and write the whole structure with ``getSettings()`` and ``setSettings()``:

.. code-block:: php

    <?php

    $settings = $email->getSettings();   // Returns an array, or [] when nothing is stored yet
    $settings['pauseFrom'] = '2026-07-01';
    $email->setSettings($settings);

``getSettings()`` always returns an array, so an Email with no stored settings returns ``[]`` rather than ``null``.

Accessing individual settings
=============================

Instead of reading and writing the whole array, you can access a single setting through a magic property prefixed with ``settings_``. The ``Email`` entity maps any property named ``settings_<key>`` to the matching ``<key>`` inside the ``settings`` array:

.. code-block:: php

    <?php

    $email->settings_pauseFrom = '2026-07-01';   // Stores 'pauseFrom' in the settings array
    $value = $email->settings_pauseFrom;          // Reads 'pauseFrom' from the settings array

Reading a key that doesn't exist returns ``null``. This mechanism doesn't affect properties that don't start with ``settings_``.

.. vale off

Because the ``settings_`` prefix resolves to a real property at runtime, you can bind a Symfony form-type field to it directly and let it round-trip through the entity. For example, expose two settings in a view template like this:

.. code-block:: twig

    {{ form_row(form.settings_pauseFrom) }}
    {{ form_row(form.settings_pauseTo) }}

This pattern lets you add new per-Email settings and surface them in a Symfony form field without writing a getter and setter for each one.

.. vale on

.. vale off

Database-sourced tokens with BuilderTokenHelper
===============================================

.. vale on

When your tokens represent database entities like Landing Pages, Assets, or Forms, use the ``BuilderTokenHelper`` to query and format them. This helper handles permission checks, search filtering, and consistent label formatting.

Getting the helper
------------------

Inject ``BuilderTokenHelperFactory`` and create a helper for your entity type:

.. code-block:: PHP

    <?php

    // plugins/HelloWorldBundle/EventListener/BuilderSubscriber.php

    declare(strict_types=1);

    namespace MauticPlugin\HelloWorldBundle\EventListener;

    use Mautic\CoreBundle\Helper\BuilderTokenHelperFactory;
    use Mautic\EmailBundle\Event\EmailOnBuildEvent;
    use Symfony\Component\EventDispatcher\EventSubscriberInterface;

    final class BuilderSubscriber implements EventSubscriberInterface
    {
        public function __construct(
            private BuilderTokenHelperFactory $builderTokenHelperFactory,
        ) {
        }

        public static function getSubscribedEvents(): array
        {
            return [
                EmailOnBuildEvent::class => ['onEmailBuild', 0],
            ];
        }

        public function onEmailBuild(EmailOnBuildEvent $event): void
        {
            // Create a helper for the 'page' model
            $tokenHelper = $this->builderTokenHelperFactory->getBuilderTokenHelper('page');
        }
    }

.. vale off

Formatting tokens with getFormattedTokens()
-------------------------------------------

.. vale on

Use ``getFormattedTokens()`` to retrieve tokens with properly formatted labels. This method accepts ``TokenFormatOptions`` to control the label format:

.. code-block:: PHP

    <?php

    use Mautic\CoreBundle\DTO\TokenFormatOptions;
    use Mautic\CoreBundle\Event\BuilderEvent;
    use Mautic\CoreBundle\Helper\BuilderTokenHelperFactory;

    public function onBuilderBuild(BuilderEvent $event): void
    {
        $tokenHelper = $this->builderTokenHelperFactory->getBuilderTokenHelper('page');
        $tokenFilter = $event->getTokenFilter();

        // Get tokens with formatted labels like "Page link: my-landing-page (123)"
        $tokens = $tokenHelper->getFormattedTokens(
            'pagelink=(\d+)',                                                // Token regex pattern
            TokenFormatOptions::linkWithId('mautic.page.token.pagelink', 'pagelink=(\d+)'),  // Format options
            'label' === $tokenFilter['target'] ? $tokenFilter['filter'] : '',                // Search filter
            'title'                                                                          // Label column
        );

        if ($tokens) {
            $event->addTokens($tokens);
        }
    }

Token format options
--------------------

The ``TokenFormatOptions`` class provides two factory methods for common label formats:

.. vale off

**Simple prefix** - Creates labels like ``Form: Contact Form``:

.. vale on

.. code-block:: PHP

    TokenFormatOptions::simplePrefix('mautic.form.form')
    // Result: "Form: Contact Form"

.. vale off

**Link with ID** - Creates labels like ``Page link: my-landing-page (456)`` for linkable entities:

.. vale on

.. code-block:: PHP

    TokenFormatOptions::linkWithId('mautic.page.token.pagelink', 'pagelink=(\d+)')
    // Result: "a:Page link: my-landing-page (456)"

The ``a:`` prefix indicates a link token. The second parameter is a regular expression pattern to extract the entity ID from the token.

Token sorting
-------------

.. vale off

Mautic automatically groups tokens in the builder dropdown by type, such as Contact, Company, Owner, Page link, Dynamic Content, Focus Item, Asset, This page, Email. Custom or unrecognized tokens fall into an 'Other' group.

.. vale on

Within the Contact group, First Name, Last Name, and Title appear first. Tokens then sort alphabetically by label within each group. The ``TokenSorter`` class constants in Mautic core define the authoritative order.

Deprecated methods
------------------

.. deprecated:: 7.2

   Mautic deprecates the following ``BuilderEvent`` methods in Mautic 7.2 and removes them in Mautic 8.0:

   - ``addTokensFromHelper()`` - Use ``BuilderTokenHelper::getFormattedTokens()`` and ``$event->addTokens()`` instead.
   - ``getTokensFromHelper()`` - Use ``BuilderTokenHelper::getFormattedTokens()`` instead.

**Migration example:**

.. code-block:: PHP

    // Before (deprecated):
    public function onEmailBuild(EmailOnBuildEvent $event): void
    {
        $event->addTokensFromHelper($tokenHelper, $tokenRegex, 'label', 'alias');
    }

    // After:
    public function onEmailBuild(EmailOnBuildEvent $event): void
    {
        $tokenHelper = $this->builderTokenHelperFactory->getBuilderTokenHelper('page');
        $tokenFilter = $event->getTokenFilter();
        $tokens = $tokenHelper->getFormattedTokens(
            $tokenRegex,
            TokenFormatOptions::simplePrefix('mautic.page.page'),
            'label' === $tokenFilter['target'] ? $tokenFilter['filter'] : '',
            'label',                                                       // Label column
            'alias'                                                        // Value column
        );

        if ($tokens) {
            $event->addTokens($tokens);
        }
    }

Custom search commands
**********************

A custom search command is a ``command:value`` search-bar filter that a User types into the Email list's search box, alongside built-in search commands such as ``is:published``. A Plugin registers its own search command by listening to three events that CoreBundle dispatches:

* ``SearchCommandEvent`` registers the command.
* ``SearchQueryEvent`` builds the ``WHERE`` clause that filters the Email list.
* ``SearchHelpEvent`` supplies the help text Mautic shows for the Email list's search commands.

Mautic wires this mechanism only for the Email list - the context ``'email'`` - and no custom search command ships by default.

A Plugin registers these listeners the same way as any Symfony event subscriber. The complete, ready-to-copy pattern is the **Example** subsection below, which registers all three events in one subscriber. Use it as the reference.

.. vale off

For supplementary background on event listeners and subscribers, see the :doc:`listeners and subscribers</plugins/event_listeners>` section.

.. vale on

.. note::

   All three events extend ``AbstractSearchEvent`` and CoreBundle dispatches them, so every listener must call ``$event->checkContext('email')`` and return early otherwise. Without this guard a listener would act outside the Email list. ``getContext()`` reads the current context, and ``checkContext(string): bool`` compares it against the context you pass.

Register the command with SearchCommandEvent
============================================

``SearchCommandEvent`` makes the Email list recognize your command as a valid search command and suggest it in the search box as the User types. Your listener calls ``addCommand()`` to add a single command string, and can read or replace the whole list with ``getCommands()`` and ``setCommands(array)``. ``EmailRepository::getSearchCommands()`` dispatches this event.

Filter the list with SearchQueryEvent
=====================================

``SearchQueryEvent`` carries the active filter and the query it's assembling. Your listener reads ``$event->getFilter()`` and compares ``$filter->command`` to the command string it registered with ``addCommand()``. When they match, it calls ``$event->setExpr(...)`` and ``$event->setParameters([...])`` to contribute the ``WHERE`` clause. Build the expression from ``$event->getQuery()`` and the entity alias from ``$event->getAlias()``. ``EmailRepository::addSearchCommandWhereClause()`` dispatches this event while it resolves a search command to its ``WHERE`` clause.

.. note::

   ``getQuery()`` may return either an ``ORM QueryBuilder`` or a ``DBAL QueryBuilder``, so your listener must not assume one or the other.

   Mautic resolves its standard search commands first, then dispatches ``SearchQueryEvent`` for Plugin listeners, and only then falls back to its built-in Email command switch. When a listener sets an expression, ``EmailRepository`` returns it and skips that switch, so a listener-supplied expression takes precedence over the built-in Email commands.

Document the command with SearchHelpEvent
=========================================

``SearchHelpEvent`` overrides the help text Mautic shows for the Email list's search commands. Your listener calls ``setHelp()`` to replace the default translation key ``mautic.email.help.searchcommands`` with its own key, so your custom command appears in that help text. ``getHelp()`` reads the current key. ``EmailController`` dispatches this event when it renders the Email list. Define the key you pass to ``setHelp()`` in your Plugin's own translation files. The Example below uses ``'mautic.helloworld.email.help.searchcommands'``. Otherwise Mautic shows the raw key instead of the help text.

Example
=======

The subscriber below registers an ``is:special`` command on the Email list and filters the list to Emails whose ``customHtml`` contains ``FINDME``. Once you enable the Plugin, type ``is:special`` into the Email list search box to see it in action.

.. code-block:: PHP

    <?php
    // plugins/HelloWorldBundle/EventListener/EmailSearchCommandSubscriber.php

    declare(strict_types=1);

    namespace MauticPlugin\HelloWorldBundle\EventListener;

    use Mautic\CoreBundle\Event\SearchCommandEvent;
    use Mautic\CoreBundle\Event\SearchHelpEvent;
    use Mautic\CoreBundle\Event\SearchQueryEvent;
    use Symfony\Component\EventDispatcher\EventSubscriberInterface;

    final class EmailSearchCommandSubscriber implements EventSubscriberInterface
    {
        public static function getSubscribedEvents(): array
        {
            return [
                SearchCommandEvent::class => ['onSearchCommand', 0],
                SearchQueryEvent::class   => ['onSearchQuery', 0],
                SearchHelpEvent::class    => ['onSearchHelp', 0],
            ];
        }

        public function onSearchCommand(SearchCommandEvent $event): void
        {
            if (!$event->checkContext('email')) {
                return;
            }

            $event->addCommand('is:special');
        }

        public function onSearchQuery(SearchQueryEvent $event): void
        {
            if (!$event->checkContext('email')) {
                return;
            }

            $filter = $event->getFilter();

            if ('is:special' !== $filter->command) {
                return;
            }

            $q     = $event->getQuery();
            $alias = $event->getAlias();

            $event->setExpr($q->expr()->like($alias.'.customHtml', ':specialMarker'));
            $event->setParameters(['specialMarker' => '%FINDME%']);
        }

        public function onSearchHelp(SearchHelpEvent $event): void
        {
            if (!$event->checkContext('email')) {
                return;
            }

            $event->setHelp('mautic.helloworld.email.help.searchcommands');
        }
    }

The :doc:`Quick filters for searches</design/quick_filters>` documentation covers a complementary task. It explains how to surface existing search commands as clickable quick-filter buttons, while this section explains how to register new commands. The two features compose, so you can register a command here and then optionally surface it as a quick-filter button as described there.

.. vale off

.. _Email A/B testing:

Email A/B testing
*****************

.. vale on

While Mautic supports :xref:`A/B testing` out of the box, you might have more complex needs to determine A/B test winner criteria.

* Use ``$event->addAbTestWinnerCriteria()`` to apply your custom logic when deciding the winner based on specific criteria.
* Set the actual A/B test results with ``$event->setAbTestResults()``.

.. vale off

A/B testing examples
====================

.. vale on

.. code-block:: PHP

    <?php
    // plugins/HelloWorldBundle/EventListener/EmailSubscriber.php

    declare(strict_types=1);

    namespace MauticPlugin\HelloWorldBundle\EventListener;

    use Mautic\CoreBundle\Helper\TemplatingHelper;
    use Mautic\EmailBundle\Event\EmailDisplayEvent;
    use Mautic\EmailBundle\Event\EmailOnBuildEvent;
    use Mautic\EmailBundle\Event\EmailSendEvent;
    use MauticPlugin\HelloWorldBundle\HelloWorldEvents;
    use Symfony\Component\EventDispatcher\EventSubscriberInterface;

    final class EmailSubscriber implements EventSubscriberInterface
    {
        private TemplatingHelper $templating;

        public function __construct(TemplatingHelper $templating)
        {
            $this->templating = $templating;
        }

        public static function getSubscribedEvents(): array
        {
            return [
                EmailOnBuildEvent::class   => ['onEmailBuild', 0],
                EmailSendEvent::class    => ['onEmailGenerate', 0],
                EmailDisplayEvent::class => ['onEmailGenerate', 0],
            ];
        }

        /**
        * Register the token and a custom A/B test winner
        */
        public function onEmailBuild(EmailOnBuildEvent $event): void
        {
            // Displays the token in the email builder, so that users can easily find it and add it to their emails
            $event->addToken('helloworld.token', 'Hello world token');

            // Add AB Test Winner Criteria
            $event->addAbTestWinnerCriteria(
                'helloworld.planetvisits',
                [
                    // Label to group by
                    'group' => 'plugin.helloworld.header',
                    
                    // Label for this specific a/b test winning criteria
                    'label' => 'plugin.helloworld.emailtokens.',

                    // Event that will be used to determine the winner
                    'event' => HelloWorldEvents::ON_DETERMINE_PLANET_VISIT_WINNER
                ]
            );
        }

        /**
        * Search and replace tokens with content
        */
        public function onEmailGenerate(EmailSendEvent $event): void
        {
            // Get content
            $content = $event->getContent();

            // Search and replace tokens
            $content = str_replace(
                '{helloworld.token}',
                $this->templating->getTemplating()->render('HelloWorldBundle:SubscribedEvents\EmailToken:token.html.php'),
                $content
            );

            // Set updated content
            $event->setContent($content);
        }
    }

.. code-block:: PHP

    <?php
    // plugins/HelloWorldBundle/EventListener/PlanetVisitSubscriber.php

    declare(strict_types=1);

    namespace MauticPlugin\HelloWorldBundle\EventListener;

    use Mautic\CoreBundle\Event\DetermineWinnerEvent;
    use MauticPlugin\HelloWorldBundle\HelloWorldEvents;
    use Symfony\Component\EventDispatcher\EventSubscriberInterface;

    final class PlanetVisitSubscriber implements EventSubscriberInterface
    {
        public static function getSubscribedEvents(): array
        {
            return [
                HelloWorldEvents::ON_DETERMINE_PLANET_VISIT_WINNER   => ['onDeterminePlanetVisitWinner', 0],
            ];
        }

        public function onDeterminePlanetVisitWinner(DetermineWinnerEvent $event): void
        {
            $event->setAbTestResults([
                'winners' => [],
                'support' => [
                    'labels' => ['label1', 'label2'],
                    'data'   => [
                        'label1' => [100,200],
                        'label2' => [200,300]
                    ],
                    'step_width' => 10
                ],
                'supportTemplate' => 'HelloWorldBundle:SubscribedEvents\AbTest:bargraph.html.php'
            ]);
        }
    }

.. code-block:: PHP

    <?php
    // plugins/HelloWorldBundle/Views/SubscribedEvents/AbTest/bargraph.html.php

    declare(strict_types=1);

    $support = $results['support'];
    $label   = 'My chart label';
    $chart   = new \Mautic\CoreBundle\Helper\Chart\BarChart($support['labels']);

    if ($support['data']) {
        foreach ($support['data'] as $datasetLabel => $values) {
            $chart->setDataset($datasetLabel, $values);
        }
    }
    ?>

    <div class="panel overflow-hidden bg-auto bg-light-xs abtest-bar-chart">
        <div class="panel-body box-layout">
            <div class="col-xs-8 align-middle">
                <h5 class="text-secondary fw-semibold mb-5">
                    <?php echo $label; ?>
                </h5>
            </div>
            <div class="col-xs-4 align-top text-end">
                <h3 class="text-secondary"><span class="fa fa-bar-chart"></span></h3>
            </div>
        </div>
        <?php echo $view->render(
            'MauticCoreBundle:Helper:chart.html.php',
            ['chartData' => $chart->render(), 'chartType' => 'bar', 'chartHeight' => 300]
        ); ?>
    </div>

.. vale off

Monitored Inbox Integration
---------------------------

.. vale on

Plugins have access to hook into the ``mautic:email:fetch`` command to fetch email from a specific inbox/folder and process the content of the message.
The Plugin also has access to inject specific search criteria for the processed messages.

To do this, the Plugin needs to add an event listener for three events:

#. ``Mautic\EmailBundle\Event\MonitoredEmailEvent`` This event injects the fields into Mautic's Configuration to configure the IMAP inbox and folder to monitor. Since Mautic 8.0, Mautic dispatches it by class name, so subscribers key on ``MonitoredEmailEvent::class``.
#. ``Mautic\EmailBundle\Event\PreFetchEmailEvent`` Mautic dispatches this event during the execution of the ``mautic:email:fetch`` command, before it fetches any messages. Call ``setCriteriaRequest()`` on it to inject search criteria for the desired messages.
#. ``Mautic\EmailBundle\Event\ParseEmailEvent`` Mautic dispatches this event with the messages that the command fetched. Call ``isApplicable()`` to confirm that the messages come from your folder, then process them with ``getMessages()``.

.. note::

   Since Mautic 8.0, all three monitored inbox events dispatch by class name, so key ``getSubscribedEvents()`` on ``MonitoredEmailEvent::class``, ``PreFetchEmailEvent::class``, and ``ParseEmailEvent::class``. Mautic removed the ``MONITORED_EMAIL_CONFIG``, ``EMAIL_PRE_FETCH``, and ``EMAIL_PARSE`` constants from ``EmailEvents``, so code that still references one of them throws a PHP fatal error - ``Error: Undefined constant``.

   Before Mautic 8.0, the pre-fetch and parse phases shared one ``ParseEmailEvent`` object. ``setCriteriaRequest()``, ``getCriteriaRequests()``, and ``getMarkAsSeenInstructions()`` now live on ``PreFetchEmailEvent``, so change the type hint of your pre-fetch listener to ``PreFetchEmailEvent``. For details, see :ref:`Mautic 8 class-name event dispatch <Mautic 8 class-name event dispatch>`.

.. code-block:: PHP

    <?php
    // plugins/HelloWorldBundle/EventListener/MonitoredInboxSubscriber.php

    declare(strict_types=1);

    namespace MauticPlugin\HelloWorldBundle\EventListener;

    use Mautic\EmailBundle\Event\MonitoredEmailEvent;
    use Mautic\EmailBundle\Event\ParseEmailEvent;
    use Mautic\EmailBundle\Event\PreFetchEmailEvent;
    use Mautic\EmailBundle\MonitoredEmail\Mailbox;
    use Symfony\Component\EventDispatcher\EventSubscriberInterface;

    final class MonitoredInboxSubscriber implements EventSubscriberInterface
    {
        private $bundle = 'HelloWorldBundle';
        private $monitor =  'deep_space_emails';

        static public function getSubscribedEvents(): array
        {
            return [
                MonitoredEmailEvent::class => ['onConfig', 0],
                PreFetchEmailEvent::class  => ['onPreFetch', 0],
                ParseEmailEvent::class     => ['onParse', 0],
            ];
        }

        /**
        * Inject the IMAP folder settings into the Configuration
        */
        public function onConfig(MonitoredEmailEvent $event): void
        {
            /**
            * The first argument is something unique to recognize this plugin.
            * The second argument should be something unique to identify this monitored inbox.
            * The third argument is the label for this monitored inbox.
            */
            $event->addFolder($this->bundle, $this->monitor, 'mautic.world.monitored_deep_space_emails');
        }

        /**
        * Inject search criteria for which messages to fetch from the configured folder.
        */
        public function onPreFetch(PreFetchEmailEvent $event): void
        {
            $event->setCriteriaRequest($this->bundle, $this->monitor, Mailbox::CRITERIA_UNSEEN. " " . Mailbox::CRITERIA_FROM ." aliens@andromeda");
        }

        /**
        * Parse the messages
        */
        public function onParse(ParseEmailEvent $event): void
        {
            if ($event->isApplicable($this->bundle, $this->monitor)) {
                $messages = $event->getMessages();

                foreach ($messages as $message) {
                    // Do something
                }
            }
        }
    }

To confirm Mautic registered the subscriber, list the event's listeners. The subscriber's class and method appear in the listing when Mautic has wired it up:

.. code-block:: console

    bin/console debug:event-dispatcher 'Mautic\EmailBundle\Event\MonitoredEmailEvent'

Email transports
----------------

Mautic supports quite some Email providers out of the box (Amazon Simple Email Service, SendGrid, etc.).
If you want to add your own Email transport, that's certainly possible.

The most important thing here is to create a service that's tagged as ``mautic.email.transport_type``, so that Mautic recognizes it as a transport type.

.. code-block:: PHP

    <?php
    // plugins/HelloWorldBundle/Config/config.php

    declare(strict_types=1);

    return [
        
        ...

        'services'    => [
            
            ...

            'other' => [
                'mautic.transport.helloworld_api' => [
                    'class'        => \MauticPlugin\HelloWorldBundle\Swiftmailer\Transport\HelloWorldApiTransport::class,
                    'serviceAlias' => 'swiftmailer.mailer.transport.%s',
                    'arguments'    => [
                        \Mautic\CoreBundle\Helper\CoreParametersHelper::class,
                    ],
                    'tag'          => 'mautic.email_transport',
                    'tagArguments' => [
                        # Translatable alias that is used as an internal key for the transport type, but also as the translation key.
                        \Mautic\EmailBundle\Model\TransportType::TRANSPORT_ALIAS => 'mautic.email.config.mailer_transport.helloworld_api',
                        # Determines which fields to show in Mautic's configuration screen (under Email Settings)
                        \Mautic\EmailBundle\Model\TransportType::FIELD_HOST      => true,
                        \Mautic\EmailBundle\Model\TransportType::FIELD_API_KEY   => true,
                        \Mautic\EmailBundle\Model\TransportType::FIELD_PASSWORD  => true,
                        \Mautic\EmailBundle\Model\TransportType::FIELD_PORT      => true,
                        \Mautic\EmailBundle\Model\TransportType::FIELD_USER      => true
                    ],
                ],
            ],
        ],
    ];

The actual implementation of the service would then look something like this:

.. code-block:: PHP

    <?php
    // plugin/HelloWorldBundle/Swiftmailer/Transport/HelloeWorldApiTransport.php

    declare(strict_types=1);

    namespace MauticPlugin\HelloWorldBundle\Swiftmailer\Transport;

    use Mautic\CoreBundle\Helper\CoreParametersHelper;
    use Mautic\EmailBundle\Swiftmailer\Transport\AbstractTokenArrayTransport;
    use Mautic\EmailBundle\Swiftmailer\Transport\CallbackTransportInterface;
    use Symfony\Component\HttpFoundation\Request;

    class HelloWorldApiTransport extends AbstractTokenArrayTransport implements \Swift_Transport, CallbackTransportInterface
    {
        private CoreParametersHelper $coreParametersHelper;

        public function __construct(CoreParametersHelper $coreParametersHelper)
        {
            $this->coreParametersHelper = $coreParametersHelper;
        }

        /**
        * @return int
        *
        * @throws \Exception
        */
        public function send(\Swift_Mime_SimpleMessage $message, &$failedRecipients = null)
        {
            $count            = 0;
            $failedRecipients = (array) $failedRecipients;

            if ($event = $this->getDispatcher()->createSendEvent($this, $message)) {
                $this->getDispatcher()->dispatchEvent($event, 'beforeSendPerformed');
                if ($event->bubbleCancelled()) {
                    return 0;
                }
            }

            try {
                // The message object contains all the email details (from/to/body/etc.)
                $from = $message->getFrom();
                $to   = $message->getTo();
                $body = $message->getBody();

                // Configuration values that were set by the user through Mautic's Configuration screen
                $host   = $this->coreParametersHelper->get('mautic.mailer_host');
                $apiKey = $this->coreParametersHelper->get('mautic.mailer_api_key');

                // Do your magic for sending the email here
                // $myService->send(...)

                // Return the number of recipients who were accepted for delivery
                return 1;
            } catch (\Exception $e) {
                $this->triggerSendError($event, $failedRecipients);
                $message->generateId();
                $this->throwException($e->getMessage());
            }

            // Return the number of recipients who were accepted for delivery
            return 0;
        }

        /**
        * @inheritdoc
        */
        public function getMaxBatchLimit(): int
        {
            return 50;
        }

        /**
        * @inheritdoc
        */
        public function getBatchRecipientCount(\Swift_Message $message, $toBeAdded = 1, $type = 'to'): int
        {
            $toCount  = is_array($message->getTo()) ? count($message->getTo()) : 0;
            $ccCount  = is_array($message->getCc()) ? count($message->getCc()) : 0;
            $bccCount = is_array($message->getBcc()) ? count($message->getBcc()) : 0;

            return null === $this->batchRecipientCount ? $this->batchRecipientCount : $toCount + $ccCount + $bccCount + $toBeAdded;
        }

        /**
        * @inheritdoc
        */
        public function getCallbackPath(): string
        {
            return 'helloworld_api';
        }

        /**
        * @inheritdoc
        */
        public function processCallbackRequest(Request $request)
        {
            $postData = json_decode($request->getContent(), true);

            // Handle the callback here
        }

        private function triggerSendError(\Swift_Events_SendEvent $evt, array &$failedRecipients): void
        {
            $failedRecipients = array_merge(
                $failedRecipients,
                array_keys((array) $this->message->getTo()),
                array_keys((array) $this->message->getCc()),
                array_keys((array) $this->message->getBcc())
            );

            if ($evt) {
                $evt->setResult(\Swift_Events_SendEvent::RESULT_FAILED);
                $evt->setFailedRecipients($failedRecipients);
                $this->getDispatcher()->dispatchEvent($evt, 'sendPerformed');
            }
        }
    }

Email stat helpers
------------------

This section is in progress. See  ``\Mautic\EmailBundle\Stats\Helper\StatHelperInterface``

Email lifecycle events
----------------------

.. vale off

Mautic dispatches events at key points in an Email's lifecycle. Plugins can use these events to react to or modify behavior when a User creates, updates, deletes, or changes the **Active** status of an Email.

.. vale on

To react when Mautic saves or deletes an Email, subscribe to the generic entity events described in :ref:`Entity save and delete events <entity save and delete events>`, and return early when the entity isn't a ``Mautic\EmailBundle\Entity\Email``.

.. vale off

Toggle 'Active' event
=====================

.. vale on

Mautic dispatches the generic ``Mautic\CoreBundle\Event\EntityTogglePublishEvent`` event when a User toggles the **Active** status of an Email. Mautic changes the status on the entity first, then dispatches the event before it saves the change to the database. Plugins can use this event to run custom logic before Mautic saves the new status.

Mautic dispatches the same event for every entity whose status a User toggles, so verify the entity type in your listener. Call ``getEntity()`` on the event to get the entity. For an Email, ``isPublished()`` returns the new **Active** status.

.. code-block:: PHP

    <?php
    // plugins/HelloWorldBundle/EventListener/EmailLifecycleSubscriber.php

    declare(strict_types=1);

    namespace MauticPlugin\HelloWorldBundle\EventListener;

    use Mautic\CoreBundle\Event\EntityTogglePublishEvent;
    use Mautic\EmailBundle\Entity\Email;
    use Symfony\Component\EventDispatcher\EventSubscriberInterface;

    final class EmailLifecycleSubscriber implements EventSubscriberInterface
    {
        public static function getSubscribedEvents(): array
        {
            return [
                EntityTogglePublishEvent::class => ['onEmailTogglePublish', 0],
            ];
        }

        public function onEmailTogglePublish(EntityTogglePublishEvent $event): void
        {
            $email = $event->getEntity();

            if (!$email instanceof Email) {
                return;
            }

            // New status, not yet saved to the database
            $isPublished = $email->isPublished();

            // Perform custom logic before Mautic saves the change
            // For example, notify an external service
        }
    }

.. vale off

Testing Email transports
************************

.. vale on
  
This document targets software developers who write Email transports based on ``Symfony Mailer`` which is available to Mautic from Mautic 5.0.  
  
This document describes Manual steps for testing and the items that you need to verify before submitting your PR for approval in case you want to add a new transport.  
  
Email components
****************

Each Email sent out by Mautic includes the following components:  
  
#. **Email Address:** (``FROM``, ``TO``, ``CC``, ``BCC``, ``REPLY-TO``): ``Unicode`` Email address in this format ``email@example.com`` or ``email+test@example.com``. Make sure that you always use the Unicode email address to accommodate special characters in languages like Arabic, Hebrew, or Chinese.  
#. **Email Name:** (``FROM``, ``TO``, ``CC``, ``BCC``, ``REPLY-TO``): ``Unicode`` Human-readable name, make sure that you always use Unicode Email address to accommodate special characters in languages like Arabic, Hebrew, or Chinese.  
#. **Subject:** ``Unicode`` string that might include emojis.  
#. **Text:** ``Unicode`` string that might include emojis.  
#. **HTML:** ``Unicode`` string that might include emojis, in HTML format.  
#. **Headers:** ``ANSI`` string pairs, ``Symfony/Mailer`` adds most of the headers, but for some transports, you need to add your own headers, so you can use the methods mentioned here: https://symfony.com/doc/current/mailer.html#message-headers, referenced in this file https://github.com/symfony/symfony/blob/HEAD/src/Symfony/Component/Mime/Header/Headers.php. 
#. **Priority:** sets the Email priority based on ``enum``
#. **Attachments:** a file with a variety of mime types, the file size shouldn't exceed a specific size provided by the transport provider, usually nothing more than 10 MB and go up to 40 MB (for the whole message, including the text, HTML, and anything embedded within the HTML)  
  
Preparing Mautic for testing
****************************

#. Create 10 Contacts with any Email address you need  
#. Create a Segment that includes the 10 Contacts  

.. vale off

Testing Email transport
***********************

.. vale on

In order to test the Email transport you need to go through the following steps:  
  
Testing the connection
======================

Go to Mautic Configuration -> Email Settings -> Click on Test Connection. If the connection works you should see **success** otherwise you should see an **error**  

.. image:: images/test-connection.png
  :width: 600
  :alt: Screenshot showing testing the connection

.. vale off

Sending a sample Email
======================

.. vale on

From the same screen where you test the connection, you can send a sample Email. Mautic sends the sample Email to the address of the currently logged in Mautic User. Check that the Email arrives.  
  
.. vale off

Upload an Asset
===============

.. vale on

Go to Components -> Assets and then upload a sample file and make sure the filename uses one of the Unicode languages - such as Arabic, Russian, German, etc.
  
.. vale off

Create a template Email
=======================

.. vale on

Go to Channels -> Emails -> New -> Template Email -> Select Blank Theme  
Use the builder to do the following:

- Embed an image  
- Add Unicode text, you can use this "نحن نحب ان نقوم ببناء Mautic"  
- Close the builder
- Go to the Advanced tab  
- Complete the ``From Name`` & ``From Address``, ``BCC``, ``Reply-To``, ``Add Attachment``, ``custom headers``, and Click on ``Auto Generate`` to create a text version of the Email  
- Save the Email and send a sample test, you should get everything you filled  
  
Create a Segment Email
======================

Go to Channels -> Emails -> New -> Segment Email -> Select Blank Theme  
Use the builder to do the following:  

- Embed an image  
- Add Unicode text, you can use this "نحن نحب ان نقوم ببناء Mautic"  
- Close the builder,  
- Go to the Advanced tab  
- Complete the ``From Name`` & ``From Address``, ``BCC``, ``Reply-To``, ``Add Attachment``, ``custom headers``, and Click on ``Auto Generate`` to create a text version of the Email  
- Save the Email and send a sample test, you should get everything you filled  

.. vale off

Send an individual Email
========================

.. vale on

Go to the Contacts section and select a Contact, then click Send an Email. You should be able to send an Email directly to that specific Contact's Email address.  
  
Send a Report Email
===================

Create a Report with any data and set it on a schedule, it should send an Email with the Report as an attachment  

.. vale off

Other Email features
====================

.. vale on

There are other places like Forget Password: they need to work as well. Please make sure you verify them. 
  
Testing transport callback  
**************************
  
Each transport should include a callback URL which Webhooks should be ``POSTed`` to, which marks Contacts who bounce as ``Do Not Contact``.

To test these callbacks you need to do the following:  
  
#. Configure an Email transport and make it the default transport  
#. Go to the URL on the following format ``/mailer/{transport}/callback`` 
#. You should get a message that says ``success`` and there should be a callback logic to handle the Webhook
