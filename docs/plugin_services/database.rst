Database or entity manager
##########################

Doctrine provides both an ORM and a DBAL layer. To work with a bundle's repositories and entities, use the entity manager by injecting ``Doctrine\ORM\EntityManagerInterface`` into your service:

.. code-block:: php

    <?php

    use Doctrine\ORM\EntityManagerInterface;

    final class ExampleService
    {
        public function __construct(private EntityManagerInterface $entityManager)
        {
        }

        public function incrementVisits(): void
        {
            $repository = $this->entityManager->getRepository(World::class);
            $worlds     = $repository->getEntities();

            foreach ($worlds as $world) {
                $world->upVisitCount();
            }

            $repository->saveEntities($worlds);
        }
    }

For direct database access, inject the DBAL connection, ``Doctrine\DBAL\Connection``, instead. In a controller, you can also reach the entity manager through the injected ``Doctrine\Persistence\ManagerRegistry``.