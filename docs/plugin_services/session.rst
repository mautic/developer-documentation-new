Session
#######

In Mautic 7, the session is part of the request. Obtain it from the current ``Request`` rather than from a ``session`` service. Inject ``Symfony\Component\HttpFoundation\RequestStack`` and call ``getSession()`` on the current request:

.. code-block:: php

    <?php

    use Symfony\Component\HttpFoundation\RequestStack;

    final class ExampleService
    {
        public function __construct(private RequestStack $requestStack)
        {
        }

        public function handleSession(): void
        {
            $session = $this->requestStack->getSession();

            // Get all session parameters
            $all = $session->all();

            // Get a specific parameter, using 'mars' as the default
            $world = $session->get('helloworld.world', 'mars');

            // Check whether a parameter exists
            if ($session->has('helloworld.world')) {
                // Do something.
            }

            // Set a session parameter
            $session->set('helloworld.world', 'mars');

            // Remove a session parameter
            $session->remove('helloworld.world');

            // Clear the whole session
            $session->clear();
        }
    }

Within a controller action, you can also type-hint ``Symfony\Component\HttpFoundation\Request`` as an argument and call ``$request->getSession()`` directly.
