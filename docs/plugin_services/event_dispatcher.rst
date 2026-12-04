Event dispatcher
################

Use the event dispatcher to dispatch your Plugin's custom events. Inject ``Symfony\Component\EventDispatcher\EventDispatcherInterface`` into your service, and always type-hint the interface since the concrete class can differ between environments:

.. code-block:: php

    <?php

    use Symfony\Component\EventDispatcher\EventDispatcherInterface;
    use MauticPlugin\HelloWorldBundle\HelloWorldEvents;
    use MauticPlugin\HelloWorldBundle\Event\ArmageddonEvent;

    final class ExampleService
    {
        public function __construct(private EventDispatcherInterface $dispatcher)
        {
        }

        public function warnTheWorld(World $world): void
        {
            $event = $this->dispatcher->dispatch(
                new ArmageddonEvent($world),
                HelloWorldEvents::ARMAGEDDON
            );

            if ($event->shouldPanic()) {
                throw new \RuntimeException('Run for the hills!');
            }
        }
    }

In Mautic 7, ``dispatch()`` takes the event object as the first argument and the event name as the second. To listen for events, register an event subscriber. See :ref:`Custom events <dispatch custom events>` to learn how to define and dispatch your Plugin's own events.
