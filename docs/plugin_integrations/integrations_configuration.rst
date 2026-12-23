.. It is a reference only page, not a part of doc tree.

:orphan:

.. vale off

Configuration Integration
#########################

.. vale on

.. vale off

.. note::

   The content for this page requires a major update. The legacy page contains outdated and potentially inaccurate information. You can still access it in the :xref:`legacy repository`.

   If you're interested in helping develop the new content for this page and others, consider joining the documentation efforts.

   Please read the :xref:`dev docs contributing guidelines` and :xref:`Contributing to Mautic’s documentation` to get started.

.. vale on

The Integration Plugin provides interfaces to display and store configuration options. You can use the ``\Mautic\PluginBundle\Entity\Integration`` object for that.

.. vale off

Register the Integration for Configuration
******************************************

.. vale on

To tell the IntegrationsBundle that this Integration has configuration options, tag the Integration or support class with ``mautic.config_integration`` in the Plugin's ``app/config.php``.

.. code-block:: php

    <?php
    return [
        // ...
        'services' => [
            // ...
            'integrations' => [
                // ...
                'helloworld.integration.configuration' => [
                    'class' => \MauticPlugin\HelloWorldBundle\Integration\Support\ConfigSupport::class,
                    'tags'  => [
                        'mautic.config_integration',
                    ],
                ],
                // ...
            ],
            // ...
        ],
        // ...
    ];

The ``ConfigSupport`` class must implement ``\Mautic\IntegrationsBundle\Integration\Interfaces\ConfigFormInterface``.

.. php:interface:: \Mautic\IntegrationsBundle\Integration\Interfaces\ConfigFormInterface

.. php:method:: public function getDisplayName(): string;

    :return: Return the Integration's display name.
    :returntype: string

.. php:method:: public function getConfigFormName(): ?string;

    :return: The name/class of the Form type to override the default or just return NULL to use the default.
    :returntype: ?string

.. php:method:: public function getConfigFormContentTemplate(): ?string;

    :return: The template to use from the controller. Return null to use the default.
    :returntype: ?string

Find the code snippet as follows,

.. code-block:: php

    <?php
    namespace MauticPlugin\HelloBundle\Integration\Support;

    use MauticPlugin\HelloWorldBundle\Form\Type\ConfigAuthType;
    use Mautic\IntegrationsBundle\Integration\Interfaces\ConfigFormInterface;
    use Mautic\IntegrationsBundle\Integration\Interfaces\ConfigFormAuthInterface;

    class ConfigSupport implements ConfigFormInterface, ConfigFormAuthInterface
    {
        public function getDisplayName(): string
        {
            return 'Hello World';
        }

        // Return null to use the default configuration Form.
        public function getConfigFormName(): ?string
        {
            return null;
        }

        // Return null to use the default template.
        public function getConfigFormContentTemplate(): ?string
        {
            return null;
        }

        /**
         * Return a custom Symfony form field type class that will be used on the Enabled/Auth tab.
         * This should include things like API credentials, URLs, etc. All values from this form fields
         * will be encrypted before being persisted.
         *
         * @link https://symfony.com/doc/4.4/form/create_custom_field_type.html#defining-the-form-type
         *
         * @return string
         */
        public function getAuthConfigFormName(): string
        {
            return ConfigAuthType::class;
        }
    }


Interfaces
**********

There are multiple interfaces that you can use to add Form Fields options to the provided configuration tabs.

.. vale off

Enabled/auth tab
================

.. vale on

These interfaces provide the configuration options for authenticating with the third party service. Read more about how to use IntegrationsBundle's  :ref:`auth providers here<components/integrations_authentication:Authentication Providers>`.


.. vale off

ConfigFormAuthInterface
-----------------------

.. vale on

The ``\Mautic\IntegrationsBundle\Integration\Interfaces\ConfigFormAuthInterface`` interface provides the Symfony Form type class that defines the fields to get stored as the API keys.

.. php:interface:: \Mautic\IntegrationsBundle\Integration\Interfaces\ConfigFormAuthInterface

.. php:method:: public function getAuthConfigFormName(): string;

    :return: The name of the Form type service for the authorization tab which should include all the fields required for the API to work.
    :returntype: string

Find the following code snippet which helps you to fetch the API keys,

.. code-block:: PHP

    <?php
    $apiKeys  = $integrationHelper->get(HelloWorldIntegration::NAME)->getIntegrationConfiguration()->getApiKeys();
    $username = $apiKeys['username'];


.. vale off

ConfigFormCallbackInterface
---------------------------

.. vale on

If the Integration leverages an auth provider that requires a callback URL or something similar, this interface, ``\Mautic\IntegrationsBundle\Integration\Interfaces\ConfigFormCallbackInterface``, provides a means to return a translation string to display in the UI.
For example, OAuth2 requires a redirect URI. If the administrator has to configure the OAuth credentials in the third party service and needs to know what URL to use in Mautic as the return URI, or callback URL, use the ``getCallbackHelpMessageTranslationKey()`` method.

.. php:interface:: \Mautic\IntegrationsBundle\Integration\Interfaces\ConfigFormCallbackInterface

.. php:method:: public function getCallbackHelpMessageTranslationKey(): string;

    :return: Message ID used in Form as description what for is used callback URL.
    :returntype: string

Feature interfaces
==================

.. vale off

ConfigFormFeatureSettingsInterface
----------------------------------

.. vale on

The interface ``\Mautic\IntegrationsBundle\Integration\Interfaces\ConfigFormFeatureSettingsInterface`` provides the Symfony Form type class. It determines what fields to display on the Features tab. These values aren't encrypted.

.. php:interface:: \Mautic\IntegrationsBundle\Integration\Interfaces\ConfigFormFeatureSettingsInterface

.. php:method:: public function getFeatureSettingsConfigFormName(): string;

    :return: The name of the Form type service for the feature settings.
    :returntype: string


.. code-block:: PHP

    <?php
    $featureSettings  = $integrationHelper->get(HelloWorldIntegration::NAME)->getIntegrationConfiguration()->getFeatureSettings();
    $doSomething      = $featureSettings['do_Something'];

.. vale off

ConfigFormFeaturesInterface
---------------------------

.. vale on


Currently the IntegrationsBundle provides default features. To use these features, implement this, ``\Mautic\IntegrationsBundle\Integration\Interfaces\ConfigFormFeaturesInterface``, interface.
``getSupportedFeatures`` returns an array of supported features.
For example, if the Integration syncs with Mautic Contacts, ``getSupportedFeatures()`` could ``return [ConfigFormFeaturesInterface::FEATURE_SYNC];``.

.. php:interface:: \Mautic\IntegrationsBundle\Integration\Interfaces\ConfigFormFeaturesInterface

.. php:attr:: public const string FEATURE_SYNC = 'sync';
.. php:attr:: public const string FEATURE_PUSH_ACTIVITY = 'push_activity';
.. php:attr:: public const string FEATURE_PUSH_LEAD = 'push_lead';

.. php:method:: public function getSupportedFeatures(): array;

    :return: An array of value => label pairs for the features this Integration supports.
    :returntype: array[]

.. vale off

PushContactInterface
--------------------

.. vale on

.. vale off

The **Push contact to integration** action in Campaigns, Forms, and Point Triggers sends a single Contact to an Integration when the action runs.

.. vale on

To make your Integration available in that action, implement ``\Mautic\IntegrationsBundle\Integration\Interfaces\PushContactInterface`` on your Integration class. In your ``ConfigSupport`` class, implement ``\Mautic\IntegrationsBundle\Integration\Interfaces\ConfigFormFeaturesInterface`` and return ``ConfigFormFeaturesInterface::FEATURE_PUSH_LEAD`` from ``getSupportedFeatures()``. The action lists the Integration after an administrator enables both the Integration and this feature. If your Integration needs API keys, also implement ``ConfigFormAuthInterface``.

.. code-block:: PHP

    <?php
    // plugins/HelloWorldBundle/Integration/Support/ConfigSupport.php

    declare(strict_types=1);

    namespace MauticPlugin\HelloWorldBundle\Integration\Support;

    use Mautic\IntegrationsBundle\Integration\Interfaces\ConfigFormFeaturesInterface;
    use Mautic\IntegrationsBundle\Integration\Interfaces\ConfigFormInterface;
    use MauticPlugin\HelloWorldBundle\Integration\HelloWorldIntegration;

    class ConfigSupport extends HelloWorldIntegration implements ConfigFormInterface, ConfigFormFeaturesInterface
    {
        public function getConfigFormName(): ?string
        {
            return null;
        }

        public function getConfigFormContentTemplate(): ?string
        {
            return null;
        }

        public function getSupportedFeatures(): array
        {
            return [
                ConfigFormFeaturesInterface::FEATURE_PUSH_LEAD => 'mautic.integration.form.feature.push_lead',
            ];
        }
    }

The action only finds an Integration that has a public service ID of ``mautic.integration.<name>``, where ``<name>`` is the Integration name in lowercase. Place your Integration class in the ``Integration`` directory of your Plugin, and name the file after the value that ``getName()`` returns, followed by ``Integration.php``. For example, use ``Integration/HelloWorldIntegration.php`` for the name ``HelloWorld``. Add the service ID as an alias in ``Config/services.php``. Your Plugin also needs a ``DependencyInjection`` extension class that loads this file, as :doc:`/plugins/autowiring` describes.

.. code-block:: PHP

    <?php
    // plugins/HelloWorldBundle/Config/services.php

    declare(strict_types=1);

    use Mautic\CoreBundle\DependencyInjection\MauticCoreExtension;
    use MauticPlugin\HelloWorldBundle\Integration\HelloWorldIntegration;
    use Symfony\Component\DependencyInjection\Loader\Configurator\ContainerConfigurator;

    return function (ContainerConfigurator $configurator): void {
        $services = $configurator->services()
            ->defaults()
            ->autowire()
            ->autoconfigure()
            ->public();

        $services->load('MauticPlugin\\HelloWorldBundle\\', '../')
            ->exclude('../{'.implode(',', MauticCoreExtension::DEFAULT_EXCLUDES).'}');

        $services->alias('mautic.integration.helloworld', HelloWorldIntegration::class);
    };

Mautic pushes a Contact only when an administrator has enabled the Integration. It calls ``pushContact()`` on the Integration that ``IntegrationsHelper`` loads, so ``getIntegrationConfiguration()->getApiKeys()`` returns the decrypted API keys. To signal that a push failed, throw ``\Mautic\IntegrationsBundle\Exception\PushContactException``. In Campaigns, Mautic records the exception's message as the reason on the failed event. Form and Point Trigger actions don't show the message.

.. php:interface:: \Mautic\IntegrationsBundle\Integration\Interfaces\PushContactInterface

.. vale off

.. php:method:: public function getPushContactConfigFormName(): string;

    :return: The Symfony Form type class for the Integration's settings on a push action, such as a list to add the Contact to. Mautic stores the submitted data as the action's ``config``.
    :returntype: string

.. php:method:: public function pushContact(Lead $contact, array $config): void;

    :param Lead $contact: The Contact to push.
    :param array $config: The action's ``config``, as submitted through the Form type from ``getPushContactConfigFormName()``.
    :returntype: void

.. vale on

The following Integration class implements the interface. ``HelloWorldClient`` stands for your own client for the third-party service's API, and ``HelloWorldPushType`` is the Form type for the action's settings.

.. code-block:: PHP

    <?php
    // plugins/HelloWorldBundle/Integration/HelloWorldIntegration.php

    declare(strict_types=1);

    namespace MauticPlugin\HelloWorldBundle\Integration;

    use Mautic\IntegrationsBundle\Exception\PushContactException;
    use Mautic\IntegrationsBundle\Integration\BasicIntegration;
    use Mautic\IntegrationsBundle\Integration\Interfaces\BasicInterface;
    use Mautic\IntegrationsBundle\Integration\Interfaces\PushContactInterface;
    use Mautic\LeadBundle\Entity\Lead;
    use MauticPlugin\HelloWorldBundle\Client\HelloWorldClient;
    use MauticPlugin\HelloWorldBundle\Form\Type\HelloWorldPushType;

    class HelloWorldIntegration extends BasicIntegration implements BasicInterface, PushContactInterface
    {
        public const string NAME = 'HelloWorld';

        public function __construct(private readonly HelloWorldClient $client)
        {
        }

        public function getName(): string
        {
            return self::NAME;
        }

        public function getDisplayName(): string
        {
            return 'Hello World';
        }

        public function getIcon(): string
        {
            return 'plugins/HelloWorldBundle/Assets/img/helloworld.png';
        }

        public function getPushContactConfigFormName(): string
        {
            return HelloWorldPushType::class;
        }

        public function pushContact(Lead $contact, array $config): void
        {
            if (empty($config['list'])) {
                throw new PushContactException('Select a list for this action.');
            }

            if (!$contact->getEmail()) {
                throw new PushContactException('The Contact has no Email address.');
            }

            $this->client->addContact($config['list'], $contact->getEmail());
        }
    }

.. code-block:: PHP

    <?php
    // plugins/HelloWorldBundle/Form/Type/HelloWorldPushType.php

    declare(strict_types=1);

    namespace MauticPlugin\HelloWorldBundle\Form\Type;

    use Symfony\Component\Form\AbstractType;
    use Symfony\Component\Form\Extension\Core\Type\TextType;
    use Symfony\Component\Form\FormBuilderInterface;

    class HelloWorldPushType extends AbstractType
    {
        public function buildForm(FormBuilderInterface $builder, array $options): void
        {
            $builder->add('list', TextType::class, [
                'label' => 'List ID',
                'attr'  => ['class' => 'form-control'],
            ]);
        }
    }

.. vale off

Contact/Company syncing interfaces
==================================

.. vale on

The IntegrationsBundle provides a sync framework for third party services to sync with Mautic's Contacts and Companies. The ``\Mautic\IntegrationsBundle\Integration\Interfaces\ConfigFormSyncInterface`` determines the configuration options for this sync feature. Refer to the method DocBlocks in the interface for more details.

Read more about how to leverage the :doc:`sync framework<integrations_sync>`.

.. vale off

Config Form notes interface
===========================

.. vale on

The interface, ``\Mautic\IntegrationsBundle\Integration\Interfaces\ConfigFormNotesInterface``, provides a way to display notes, either info or warning, on the Plugin configuration Form.

Read more about to how-tos :doc:`here<integrations_configuration_form_notes>`
