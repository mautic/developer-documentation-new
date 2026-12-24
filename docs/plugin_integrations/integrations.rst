Getting started with Integrations
#################################

.. vale off

.. note::

   The content for this page requires a major update. The legacy page contains outdated and potentially inaccurate information. You can still access it in the :xref:`legacy repository`.

   If you're interested in helping develop the new content for this page and others, consider joining the documentation efforts.

   Please read the :xref:`dev docs contributing guidelines` and :xref:`Contributing to Mautic’s documentation` to get started.

.. vale on

Each Integration provides its unique name as registered with Mautic, an icon, and a display name. When an Integration registers, the Integration helper classes manage the ``\Mautic\PluginBundle\Entity\Integration`` object through ``\Mautic\IntegrationsBundle\Integration\Interfaces\IntegrationInterface``. It handles decryption and encryption of the Integration's API keys, so the implementing code never has to.

----

.. vale off

Registering the Integration
***************************

.. vale on

All Integrations, whether using the config, auth, or sync interfaces, must have a class that registers itself with Mautic. The Integration should list on the ``/s/plugins`` UI route.

Register the Integration class as a service in the Plugin's ``Config/services.php``, with ``autowire()`` and ``autoconfigure()`` turned on. Because the class implements ``BasicInterface``, autoconfiguration tags it with ``mautic.basic_integration``. Add an alias with the service ID ``mautic.integration.<name>``, where ``<name>`` is the Integration name in lowercase. Mautic loads the Integration for the Plugins list by this ID. Your Plugin also needs a ``DependencyInjection`` extension class that loads this file, as :ref:`Plugins/Autowiring:Autowiring` describes.

.. code-block:: php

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

The ``HelloWorldIntegration`` needs to implement ``\Mautic\IntegrationsBundle\Integration\Interfaces\IntegrationInterface`` and ``\Mautic\IntegrationsBundle\Integration\Interfaces\BasicInterface`` interfaces. Most use cases can simply extend the ``\Mautic\IntegrationsBundle\Integration\BasicIntegration`` abstract class.

.. php:class:: \Mautic\IntegrationsBundle\Integration\BasicIntegration

    .. php:method:: public function getName(): string;

        :return: Return the Integration's name.
        :returntype: string

    .. php:method:: public function getDisplayName(): string;

        :return: Return the Integration's display name.
        :returntype: string

    .. php:method:: public function getIcon(): string;

        :return: Get the path to the Integration's icon.
        :returntype: string

.. code-block:: php

    <?php
    namespace MauticPlugin\HelloWorldBundle\Integration;

    use Mautic\IntegrationsBundle\Integration\BasicIntegration;
    use Mautic\IntegrationsBundle\Integration\Interfaces\BasicInterface;
    use Mautic\IntegrationsBundle\Integration\Interfaces\IntegrationInterface;

    class HelloWorldIntegration extends BasicIntegration
    {
        const NAME = 'HelloWorld';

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
    }

.. note:: 
   ``HelloWorldIntegration::NAME`` must only contain letters such as a-z or A-Z.

Integration authentication
**************************

If the Integration requires authentication with the third party service:

1. :ref:`Register the Integration <plugin_integrations/integrations_authentication:Register the Integration for Authentication>` as an Integration that requires authentication options.
2. Create a custom Symfony Form type for the required credentials and return it as part of the :ref:`config interface <plugin_integrations/integrations_configuration:ConfigFormAuthInterface>`.
3. Create a custom service that builds and configures the Guzzle client required to authenticate and communicate with the third party service. Use an :ref:`existing supported factory or create a new one <plugin_integrations/integrations_authentication:Authentication Providers>`.

Integration configuration
*************************

If the Integration has extra configuration settings for features unique to it:

1. :ref:`Register the Integration <plugin_integrations/integrations_configuration:Register the Integration for configuration>` as an Integration that requires configuration options.
2. Create a custom Symfony Form type for the features and return it as part of the :ref:`Config Form feature setting interface <plugin_integrations/integrations_configuration:ConfigFormFeatureSettingsInterface>`.

.. vale off

Integration Sync Engine
***********************

.. vale on

If the Integration syncs with Mautic's Contacts and/or Companies:

1. Read about :ref:`the Sync Engine <plugin_integrations/integrations_sync:Sync Engine>`.

.. vale off

Integration Builders
********************

.. vale on

If the Integration includes a Builder, Email, or Landing Page:

1. :ref:`Register the Integration <plugin_integrations/integrations_builder:Register the Integration as a builder>` as an Integration that provides a custom builder.
2. Configure what featured builders the Integration supports (Mautic currently supports 'Email' and 'Landing Page' builders).

.. vale off

Config Form notes interface
***************************

.. vale on

.. vale off

The interface, ``\Mautic\IntegrationsBundle\Integration\Interfaces\ConfigFormNotesInterface``, provides a way to add notes - either info or warning - to the Plugin configuration form.

Learn more about it on :ref:`Integration configuration Form notes <plugin_integrations/integrations_configuration_form_notes:Integration configuration form notes>`.

.. vale on
