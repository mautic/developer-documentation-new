Plugin config helper
####################

Use ``Mautic\CoreBundle\Helper\BundleHelper`` to read the configuration array declared in a Plugin's ``Config/config.php`` file. Inject the helper into your service:

.. code-block:: php

    <?php

    use Mautic\CoreBundle\Helper\BundleHelper;

    final class ExampleService
    {
        public function __construct(private BundleHelper $bundleHelper)
        {
        }

        public function readMenu(): array
        {
            return $this->bundleHelper->getBundleConfig('HelloWorldBundle', 'menu', true);
        }
    }

``getBundleConfig(string $bundleName, string $configKey = '', bool $includePlugins = false)`` returns the requested section of a bundle or Plugin's configuration. Omit ``$configKey`` to return the whole configuration array. The method throws an exception when the bundle or the requested key doesn't exist. ``BundleHelper`` also provides ``getMauticBundles()`` and ``getPluginBundles()`` to list the registered bundles and Plugins.