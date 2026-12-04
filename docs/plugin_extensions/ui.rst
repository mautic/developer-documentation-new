UI - User Interface
###################

.. vale off

.. note::

   The content for this page requires a major update. The legacy page contains outdated and potentially inaccurate information. You can still access it in the :xref:`legacy repository`.

   If you're interested in helping develop the new content for this page and others, consider joining the documentation efforts.

   Please read the :xref:`dev docs contributing guidelines` and :xref:`Contributing to Mautic’s documentation` to get started.

.. vale on

.. vale off

Injecting buttons
*****************

.. vale on

Mautic dispatches the ``Mautic\CoreBundle\Event\CustomButtonEvent`` for Plugins to register their buttons. Listeners key on this event class and receive the ``CustomButtonEvent`` object. Register the event using the ``addButton`` method as described below.

.. php:class:: Mautic\CoreBundle\Event\CustomButtonEvent

    .. php:method:: public function getLocation()

        :return: Requested location for the button.

    .. php:method:: public function getButtons()

        :return: Array of registered buttons.
        :returntype: array

    .. php:method:: public function addButtons(array $buttons, $location = null, $route = null)

        :param array[] $buttons: Array of buttons.
        :param string $location: Location of the button to be placed.
        :param string $route: Route.

    .. php:method:: public function addButton(array $button, $location = null, $route = null)

        :param array[] $button: :ref:`Details for button<components/ui:Button Array Format>`.
        :param string $location: Location of the button to be placed.
        :param string $route: Route.

A Plugin can inject the buttons into the following places in Mautic's UI.

.. list-table::
    :header-rows: 1

    *   - Location
        - Description
    *   - ``\Mautic\CoreBundle\Twig\Helper\ButtonHelper::LOCATION_LIST_ACTIONS``
        - Drop down actions per each item in list views.
    *   - ``\Mautic\CoreBundle\Twig\Helper\ButtonHelper::LOCATION_TOOLBAR_ACTIONS``
        - Top right preceding list view tables to the right of the table filter. Preferably buttons with icons only.
    *   - ``\Mautic\CoreBundle\Twig\Helper\ButtonHelper::LOCATION_TOOLBAR_BULK_ACTIONS``
        - Bulk actions in the list view toolbar, which apply to the selected items.
    *   - ``\Mautic\CoreBundle\Twig\Helper\ButtonHelper::LOCATION_PAGE_ACTIONS``
        - Main UI buttons to the right of the title: new, edit, and so forth. Primary buttons display as buttons, and the others appear in a drop-down.
    *   - ``\Mautic\CoreBundle\Twig\Helper\ButtonHelper::LOCATION_NAVBAR``
        - Top of the UI to the left of the account/profile menu. Buttons with text and/or icons.
    *   - ``\Mautic\CoreBundle\Twig\Helper\ButtonHelper::LOCATION_BULK_ACTIONS``
        - Buttons inside the bulk drop-down, around the ``checkall`` checkbox of lists.

Buttons use a priority system to determine the order.
The higher the priority, the button displayed closer to first the button.
The lower the priority, the button displayed closer to the last.
For a button drop-down, setting a button as ``primary`` displays the button in the button group rather than the drop-down.

.. vale off

Registering Integration to inject buttons
=========================================

.. vale on

.. code-block:: php

    <?php
    // plugins/HelloWorldBundle/Event/ButtonSubscriber.php

    namespace MauticPlugin\HelloWorldBundle\EventListener;


    use Mautic\CoreBundle\Event\CustomButtonEvent;
    use Mautic\CoreBundle\Twig\Helper\ButtonHelper;
    use Mautic\LeadBundle\Entity\Lead;
    use Symfony\Component\EventDispatcher\EventSubscriberInterface;
    use Symfony\Component\Routing\RouterInterface;
    use Symfony\Contracts\Translation\TranslatorInterface;

    class ButtonSubscriber implements EventSubscriberInterface
    {
        public function __construct(
            private TranslatorInterface $translator,
            private RouterInterface $router,
        ) {
        }

        public static function getSubscribedEvents(): array
        {
            return [
                CustomButtonEvent::class => ['injectViewButtons', 0]
            ];
        }

        public function injectViewButtons(CustomButtonEvent $event): void
        {
            // Injects a button into the toolbar area for any page with a high priority (displays closer to first)
            $event->addButton(
                [
                    'attr'      => [
                        'class'       => 'btn btn-default btn-sm btn-nospin',
                        'data-toggle' => 'ajaxmodal',
                        'data-target' => '#MauticSharedModal',
                        'href'        => $this->router->generate('mautic_world_action', ['objectAction' => 'doSomething']),
                        'data-header' => 'Extra Button',
                    ],
                    'tooltip'   => $this->translator->trans('mautic.world.dosomething.btn.tooltip'),
                    'iconClass' => 'fa fa-star',
                    'priority'  => 255,
                ],
                ButtonHelper::LOCATION_TOOLBAR_ACTIONS
            );

            //
            if ($lead = $event->getItem()) {
                if ($lead instanceof Lead) {
                    $sendEmailButton = [
                        'attr'      => [
                            'data-toggle' => 'ajaxmodal',
                            'data-target' => '#MauticSharedModal',
                            'data-header' => $this->translator->trans(
                                'mautic.world.dosomething.header',
                                ['%email%' => $event->getItem()->getEmail()]
                            ),
                            'href'        => $this->router->generate(
                                'mautic_world_action',
                                ['objectId' => $event->getItem()->getId(), 'objectAction' => 'doSomething']
                            ),
                        ],
                        'btnText'   => 'Extra Button',
                        'iconClass' => 'fa fa-star',
                        'primary'   => true,
                        'priority'  => 255,
                    ];

                    // Inject a button into the page actions for the specified route (in this case /s/contacts/view/{contactId})
                    $event
                        ->addButton(
                            $sendEmailButton,
                            // Location of where to inject the button; this can be an array of multiple locations
                            ButtonHelper::LOCATION_PAGE_ACTIONS,
                            ['mautic_contact_action', ['objectAction' => 'view']]
                        )
                        // Inject a button into the list actions for each contact on the /s/contacts page
                        ->addButton(
                            $sendEmailButton,
                            ButtonHelper::LOCATION_LIST_ACTIONS,
                            'mautic_contact_index'
                        );
                }
            }
        }
    }

.. vale off

Button array format
===================

.. vale on

The array defining the button can include the following keys:

.. list-table::
    :header-rows: 1

    *   - Key
        - Type
        - Description
    *   - ``attr``
        - array[]
        - Array of attributes to appended to the button (data attributes, href, etc)
    *   - ``btnText``
        - string
        - Text to display for the button
    *   - ``iconClass``
        - string
        - Font Awesome class to use as the icon within the button
    *   - ``tooltip``
        - string
        - Text to display as a tooltip
    *   - ``primary``
        - boolean
        - For button drop-down formats, this displays the button in the group rather than in the drop-down
    *   - ``priority``
        - int
        - Determines the order of buttons. The higher the priority, the button displayed closer to the first button. Buttons with the same priority get ordered alphabetically.

If a button is to display a confirmation modal, the key ``confirm``  is a must. A ``confirm`` array  can have the following keys:

.. list-table::
    :header-rows: 1

    *   - Key
        - Type
        - Description
    *   - ``message``
        - string
        - Translated message to display in the confirmation window
    *   - ``confirmText``
        - string
        - Text to display as the confirm button
    *   - ``confirmAction``
        - string
        - href of the button
    *   - ``cancelText``
        - string
        - Text to display as the cancel button
    *   - ``cancelCallback``
        - string
        - Mautic namespaced JavaScript method to execute when the cancel button clicked.
    *   - ``confirmCallback``
        - string
        - Mautic namespaced JavaScript method to execute when the confirm button clicked
    *   - ``precheck``
        - string
        - Mautic namespaced JavaScript method to executed before displaying the confirmation modal
    *   - ``btnClass``
        - string
        - Class for the button
    *   - ``iconClass``
        - string
        - Font Awesome class to use as the icon
    *   - ``btnTextAttr``
        - string
        - string of attributes to append to the button's inner text
    *   - ``attr``
        - array[]
        - Array of attributes to append to the button's outer tag
    *   - ``tooltip``
        - string
        - Translated string to display as a tooltip
    *   - ``tag``
        - string
        - Tag to use as the button. Defaults to an ``a`` tag.
    *   - ``wrapOpeningTag``
        - string
        - Tag or HTML to wrap the button in. Defaults to nothing.
    *   - ``wrapClosingTag``
        - string
        - Tag or HTML to close ``wrapOpeningTag``. Defaults to nothing.

On the same nested level as the ``confirm`` key can include ``primary`` and/or ``priority``.

.. vale off

Injecting Email preview buttons
*******************************

.. vale on

The Email preview download view shows a bar with Contact and Company lookup fields and buttons that download the rendered preview. Mautic adds a **Download HTML** button. A Plugin can add its own buttons to the same bar, for example to export the preview in another file format.

This bar doesn't use the Button locations from the preceding sections. Instead, the ``@MauticEmail/Email/preview.html.twig`` template calls ``customContent('email.preview.buttons', _context)``, which dispatches the ``Mautic\CoreBundle\Event\CustomContentEvent``. Listeners key on this event class and receive the ``CustomContentEvent`` object, as described in :ref:`Injecting custom content <plugin_extensions/ui:Injecting custom content>`. Because other templates dispatch the same event, call ``checkContext()`` with the template name and the ``email.preview.buttons`` context before adding anything. Then add a template with ``addTemplate()`` or rendered HTML with ``addContent()``.

``getVars()`` returns the view's template variables, which include the following keys:

.. list-table::
    :header-rows: 1

    *   - Key
        - Description
    *   - ``objectId``
        - ID of the Email in the preview.
    *   - ``objectType``
        - ``real`` for the Email's current content, or ``draft`` for its draft.
    *   - ``contactId``
        - ID of the Contact selected in the bar. It's ``0`` when the User hasn't selected a Contact or doesn't have permission to view the selected one.
    *   - ``companyId``
        - ID of the Company selected in the bar, or ``0`` when the User hasn't selected a Company.
    *   - ``previewPageUrl``
        - Absolute URL of the rendered preview that the view embeds.

The ``@MauticEmail/Email/preview_button_link.html.twig`` template renders a button-styled link from ``url`` and ``label`` variables. Reuse it so a Plugin's button matches the **Download HTML** button.

.. code-block:: php

    <?php
    // plugins/HelloWorldBundle/EventListener/EmailPreviewButtonSubscriber.php

    declare(strict_types=1);

    namespace MauticPlugin\HelloWorldBundle\EventListener;

    use Mautic\CoreBundle\Event\CustomContentEvent;
    use Symfony\Component\EventDispatcher\EventSubscriberInterface;
    use Symfony\Component\Routing\Generator\UrlGeneratorInterface;
    use Symfony\Contracts\Translation\TranslatorInterface;

    class EmailPreviewButtonSubscriber implements EventSubscriberInterface
    {
        public function __construct(
            private UrlGeneratorInterface $urlGenerator,
            private TranslatorInterface $translator,
        ) {
        }

        public static function getSubscribedEvents(): array
        {
            return [
                CustomContentEvent::class => ['injectButton', 0],
            ];
        }

        public function injectButton(CustomContentEvent $event): void
        {
            if (!$event->checkContext('@MauticEmail/Email/preview.html.twig', 'email.preview.buttons')) {
                return;
            }

            $vars = $event->getVars();

            $event->addTemplate('@MauticEmail/Email/preview_button_link.html.twig', [
                // A route your Plugin defines to generate the exported file
                'url'   => $this->urlGenerator->generate('mautic_helloworld_email_export', [
                    'objectId'   => $vars['objectId'],
                    'objectType' => $vars['objectType'],
                    'contactId'  => $vars['contactId'],
                    'companyId'  => $vars['companyId'],
                ]),
                'label' => $this->translator->trans('mautic.helloworld.email.preview.download_pdf'),
            ]);
        }
    }

Pass ``contactId`` and ``companyId`` to the Plugin's route so the exported file uses the same Contact and Company tokens as the preview. Because a User can change these IDs in the request URL, verify permissions in the Plugin's Controller before returning data:

* Verify that the User can view the Email and the selected Contact, as Mautic's own download does.
* Verify that the User can view the selected Company. Mautic's own download doesn't verify Company access. The Company lookup field only lists Companies the User owns, or unowned Companies the User created, unless the User has permission to view other Users' Contacts. Apply the same rule to ``companyId`` before returning Company data.

.. vale off

Defining button locations
*************************

.. vale on

.. code-block:: twig

    {% set dropdownOpenHtml %}
        <button type="button" class="btn btn-default btn-nospin dropdown-toggle" data-bs-toggle="dropdown" aria-expanded="false"><i class="fa fa-caret-down"></i></button>
        <ul class="dropdown-menu dropdown-menu-end" role="menu">
    {% endset %}

    {{ buttonReset('custom_location', constant('Mautic\\CoreBundle\\Twig\\Helper\\ButtonHelper::TYPE_BUTTON_DROPDOWN')) }}
    {{ buttonsRender(dropdownOpenHtml, '</ul>')|raw }}


A Plugin can define its own locations that other Plugins can leverage by using the ``buttonReset`` and ``buttonsRender`` Twig functions.

There are three types of button groups supported:

.. list-table::
    :header-rows: 1

    *   - Type
        - Description
    *   - ``\Mautic\CoreBundle\Twig\Helper\ButtonHelper::TYPE_BUTTON_DROPDOWN``
        - Primary buttons renders in a button group while others in a drop-down menu.
    *   - ``\Mautic\CoreBundle\Twig\Helper\ButtonHelper::TYPE_DROPDOWN``
        - Buttons displayed in a drop-down menu.
    *   - ``\Mautic\CoreBundle\Twig\Helper\ButtonHelper::TYPE_GROUP``
        - A group of buttons side by side.

``buttonReset`` takes the location as its first argument and the group type as its second argument. The group type defaults to ``TYPE_GROUP``, so pass ``TYPE_BUTTON_DROPDOWN`` as shown in the preceding example to render a drop-down.

Only ``TYPE_BUTTON_DROPDOWN`` uses the HTML you pass to ``buttonsRender``. Mautic inserts the opening HTML after the primary buttons and, when it does, appends the closing HTML after the last button. ``TYPE_DROPDOWN`` and ``TYPE_GROUP`` ignore these arguments. For ``TYPE_DROPDOWN``, Mautic renders each button inside an ``<li>`` element, so your template provides the surrounding menu markup.

Injecting custom content
************************

Mautic dispatches the ``Mautic\CoreBundle\Event\CustomContentEvent`` so Plugins can inject custom content into Mautic's templates. A template exposes an injection point with the ``customContent`` Twig function, which passes a context name and the current template variables. The context name identifies the injection point within that template. Listeners key on this event class and receive the ``CustomContentEvent`` object. A listener calls ``checkContext()`` to confirm the hook is firing at the intended view and context, then adds either rendered HTML with ``addContent()`` or a template with ``addTemplate()``. The preceding section documents button injection, which follows the same dispatch pattern through ``CustomButtonEvent`` but delivers a different event object.

.. php:class:: Mautic\CoreBundle\Event\CustomContentEvent

    .. php:method:: public function checkContext($viewName, $context)

        Returns ``true`` when the current view name and context both match the given values, so a listener injects only where intended.

        :param string $viewName: Name of the template to match.
        :param string $context: Context string to match.
        :returntype: bool

    .. php:method:: public function getViewName()

        :return: Name of the template rendering the hook.

    .. php:method:: public function getContext()

        :return: Context string passed to the hook.

    .. php:method:: public function getVars()

        :return: Template variables passed to the hook.
        :returntype: array

    .. php:method:: public function addContent($content)

        Appends rendered HTML at the hook.

        :param string $content: Rendered HTML to inject.

    .. php:method:: public function addTemplate($template, array $vars = [])

        Renders a template at the hook with the given variables.

        :param string $template: Template to render at the hook.
        :param array $vars: Variables passed to the template.

    .. php:method:: public function getContent()

        :return: Array of rendered content fragments added by listeners.
        :returntype: array

Registering a custom content listener
=====================================

A Plugin registers a listener as an event subscriber. When the subscribed context matches, the following subscriber injects content into the right-hand column of the Email detail view:

.. code-block:: php

    <?php

    declare(strict_types=1);

    namespace MauticPlugin\HelloWorldBundle\EventListener;

    use Mautic\CoreBundle\Event\CustomContentEvent;
    use Symfony\Component\EventDispatcher\EventSubscriberInterface;

    class EmailDetailsSidebarSubscriber implements EventSubscriberInterface
    {
        public static function getSubscribedEvents(): array
        {
            return [
                CustomContentEvent::class => ['injectContent', 0],
            ];
        }

        public function injectContent(CustomContentEvent $event): void
        {
            if ($event->checkContext('@MauticEmail/Email/details.html.twig', 'right.section.start')) {
                $event->addContent('<div class="panel">Custom Email content</div>');

                // Alternatively, render a template with the hook's variables:
                // $event->addTemplate('@HelloWorld/Email/sidebar.html.twig', $event->getVars());
            }
        }
    }

The Email detail view is ``@MauticEmail/Email/details.html.twig``. It calls ``customContent('right.section.start', _context)`` in its right-hand column, which exposes the ``right.section.start`` context as an injection point that a Plugin's listener subscribes to. Mautic's own ``EmailDetailsRightColumnSubscriber`` uses this context to render A/B test details. Other Mautic templates expose their own ``customContent`` contexts, so a listener must always narrow to the intended view and context with ``checkContext()``.

The Company views and the import mapping step expose the following contexts. Pass the template and the context to ``checkContext()``.

.. list-table::
    :widths: 30 30 40
    :header-rows: 1

    *   - Template
        - Context
        - Location
    *   - ``@MauticLead/Company/company.html.twig``
        - ``company.engagement.before``
        - Before the engagements chart in the main column.
    *   - ``@MauticLead/Company/company.html.twig``
        - ``company.engagement.after``
        - After the engagements chart, before the Company's Contacts.
    *   - ``@MauticLead/Company/company.html.twig``
        - ``company.tabs``
        - Tab controls after the **Contacts** tab. Add the matching pane at ``company.tabs.content``.
    *   - ``@MauticLead/Company/company.html.twig``
        - ``company.tabs.content``
        - Tab panes after the Contacts pane.
    *   - ``@MauticLead/Company/company.html.twig``
        - ``company.contacts.after``
        - After the Company's Contacts, at the bottom of the main column.
    *   - ``@MauticLead/Company/company.html.twig``
        - ``company.sidebar.top``
        - Top of the right-hand sidebar column.
    *   - ``@MauticLead/Company/company.html.twig``
        - ``company.sidebar.bottom``
        - Bottom of the right-hand sidebar column.
    *   - ``@MauticLead/Company/form_standalone.html.twig``
        - ``company.form.sidebar``
        - Left column of the Company create and edit view, after the field group list.
    *   - ``@MauticLead/Import/_mapping_form.html.twig``
        - ``import.defaults``
        - Inside the import defaults panel. The hook passes ``objectName``, so compare it in ``$event->getVars()`` to target one import object, such as Companies.
