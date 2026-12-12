Model factory
#############

Use ``Mautic\CoreBundle\Factory\ModelFactory`` when you don't know which model a service needs until runtime. For example, the Channel and Channel ID might live in the database, and your code has to look up the Channel entity. Inject the factory into your service:

.. code-block:: php

    <?php

    use Mautic\CoreBundle\Factory\ModelFactory;

    final class ExampleService
    {
        public function __construct(private ModelFactory $modelFactory)
        {
        }

        public function describeChannelEntity(string $channel, int $channelId): void
        {
            if ($this->modelFactory->hasModel($channel)) {
                $model = $this->modelFactory->getModel($channel);

                if ($entity = $model->getEntity($channelId)) {
                    echo $entity->getName();
                }
            }
        }
    }

The factory exposes two methods: ``hasModel(string $modelNameKey)`` checks whether a model exists, and ``getModel(string $modelNameKey)`` returns it. Both take the same key format as the controller ``getModel()`` helper - so ``email`` resolves to ``Mautic\EmailBundle\Model\EmailModel``.

.. tip::

   When you know the model at build time, inject the model class directly instead of resolving it through the factory.
