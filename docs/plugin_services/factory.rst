Factory
#######

.. warning::

   ``Mautic\Factory\MauticFactory`` doesn't exist in Mautic 7. Mautic deprecated it in Mautic 2.0 and removed it in Mautic 3.0. Use dependency injection instead.

Earlier Mautic versions exposed a single ``MauticFactory`` service - available as ``$this->factory`` in controllers and models - that aggregated many dependencies. Mautic 7 autowires services, so you inject the specific services you need directly through the constructor:

.. code-block:: php

    <?php

    use Doctrine\ORM\EntityManagerInterface;
    use Mautic\CoreBundle\Helper\CoreParametersHelper;
    use Mautic\CoreBundle\Helper\UserHelper;

    final class ExampleService
    {
        public function __construct(
            private EntityManagerInterface $entityManager,
            private CoreParametersHelper $coreParametersHelper,
            private UserHelper $userHelper,
        ) {
        }
    }

To resolve a model whose type isn't known until runtime, inject :doc:`Model factory</plugin_services/model_factory>` instead of the removed factory.
