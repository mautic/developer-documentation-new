Reports
#######

To add and render custom Reports in Mautic, your Plugin needs to listen to the following events:

* ``\Mautic\ReportBundle\Event\ReportBuilderEvent``
* ``\Mautic\ReportBundle\Event\ReportGeneratorEvent``
* ``\Mautic\ReportBundle\Event\ReportGraphEvent``

.. note::

   Since Mautic 8, subscribers key ``getSubscribedEvents()`` on the event class - for example, ``ReportBuilderEvent::class`` - rather than a ``ReportEvents`` constant. For why this changed and what breaks if you don't re-key, see :ref:`Mautic 8 class-name event dispatch <Mautic 8 class-name event dispatch>`.

If you're updating an existing Plugin, replace each ``ReportEvents`` constant with its event class:

.. list-table:: Migrating from ``ReportEvents`` constants
    :widths: 50 50
    :header-rows: 1

    * - Mautic 7 constant
      - Mautic 8 event class
    * - ``ReportEvents::REPORT_ON_BUILD``
      - ``ReportBuilderEvent``
    * - ``ReportEvents::REPORT_ON_GENERATE``
      - ``ReportGeneratorEvent``
    * - ``ReportEvents::REPORT_ON_GRAPH_GENERATE``
      - ``ReportGraphEvent``

.. code-block:: php

   <?php
   // plugins\HelloWorldBundle\EventListener\ReportSubscriber
   
   namespace MauticPlugin\HelloWorldBundle\EventListener;

   use Mautic\CoreBundle\EventListener\CommonSubscriber;
   use Mautic\CoreBundle\Helper\GraphHelper;
   use Mautic\ReportBundle\Event\ReportBuilderEvent;
   use Mautic\ReportBundle\Event\ReportGeneratorEvent;
   use Mautic\ReportBundle\Event\ReportGraphEvent;
   use Mautic\CoreBundle\Helper\Chart\ChartQuery;
   use Mautic\CoreBundle\Helper\Chart\LineChart;

   final class ReportSubscriber extends CommonSubscriber
   {
      public static function getSubscribedEvents(): array
      {
         return [
               ReportBuilderEvent::class => ['onReportBuilder', 0],
               ReportGeneratorEvent::class => ['onReportGenerate', 0],
               ReportGraphEvent::class => ['onReportGraphGenerate', 0],
         ];
      }

      public function onReportBuilder(ReportBuilderEvent $event): void
      {
         if ($event->checkContext(['worlds'])) {
               $prefix = 'w.';
               $columns = [
                  $prefix . 'visit_count' => [
                     'label' => 'mautic.hellobundle.report.visit_count',
                     'type' => 'int',
                  ],
                  $prefix . 'world' => [
                     'label' => 'mautic.hellobundle.report.world',
                     'type' => 'text',
                  ],
               ];

               $columns = $filters = array_merge(
                  $columns,
                  $event->getStandardColumns($prefix),
                  $event->getCategoryColumns()
               );

               $filters[$prefix . 'world']['type'] = 'select';
               $filters[$prefix . 'world']['list'] = [
                  'earth' => 'Earth',
                  'mars' => 'Mars',
               ];

               // Filter-only entry, handled by the ReportFilterConditionEvent subscriber
               $filters[$prefix . 'moon'] = [
                  'label' => 'mautic.hellobundle.report.moon',
                  'type' => 'select',
                  'list' => [
                     'luna' => 'Luna',
                     'phobos' => 'Phobos',
                  ],
               ];

               $event->addTable('worlds', [
                  'display_name' => 'mautic.helloworld.worlds',
                  'columns' => $columns,
                  'filters' => $filters,
               ]);

               $event->addGraph('worlds', 'line', 'mautichellobundle.graph.line.visits');
         }
      }

      public function onReportGenerate(ReportGeneratorEvent $event): void
      {
         $context = $event->getContext();
         if ($context == 'worlds') {
               $qb = $event->getQueryBuilder();
               $qb->from(MAUTIC_TABLE_PREFIX . 'worlds', 'w');
               $event->addCategoryLeftJoin($qb, 'w');
               $event->setQueryBuilder($qb);
         }
      }

      public function onReportGraphGenerate(ReportGraphEvent $event): void
      {
         if (!$event->checkContext('worlds')) {
               return;
         }

         $graphs = $event->getRequestedGraphs();
         $qb = $event->getQueryBuilder();

         foreach ($graphs as $graph) {
               $queryBuilder = clone $qb;
               $options = $event->getOptions($graph);
               $chartQuery = clone $options['chartQuery'];
               $chartQuery->applyDateFilters($queryBuilder, 'date_added', 'v');

               switch ($graph) {
                  case 'mautic.hellobundle.graph.line.visits':
                     $chart = new LineChart(null, $options['dateFrom'], $options['dateTo']);
                     $chartQuery->modifyTimeDataQuery($queryBuilder, 'date_added', 'v');
                     $visits = $chartQuery->loadAndBuildTimeData($queryBuilder);
                     $chart->setDataset(
                           $options['translator']->trans('mautic.hellobundle.graph.line.visits'),
                           $visits
                     );
                     $data = $chart->render();
                     $data['name'] = $graph;
                     $data['iconClass'] = 'fa-tachometer';
                     $event->setGraph($graph, $data);
                     break;
               }
         }
      }
   }

.. vale off

Defining a Report
*****************

.. vale on

Mautic dispatches the ``ReportBuilderEvent`` event to define a Report. In this event, the Plugin defines:

* The Report context
* Available columns for table data
* Available filters for the table data - defaults to columns
* Available graphs

Column definition
=================

Each column array can include the following properties:

.. list-table::
    :widths: 20 20 60
    :header-rows: 1

    * - Key
      - Type
      - Description
    * - ``label``
      - string
      - **Required.**
      
        The language string for the column.
    * - ``type``
      - string
      - **Required.**
      
        Column type.
    * - ``alias``
      - string
      - An alias for the returned value. Useful in conjunction with ``formula``.
    * - ``formula``
      - string
      - SQL formula instead of a column. For example, ``SUBSTRING_INDEX(e.type, \'.\', 1)``.
    * - ``link``
      - string
      - Route name to convert the value into a hyperlink. Typically used with an entity's ID. The route must accept ``objectAction`` and ``objectId`` parameters.
    * - ``prefix``
      - string
      - Text to prepend to the displayed value. For formula columns, this separates display formatting from the underlying numeric value, ensuring proper sorting. For example, ``'prefix' => '$'`` for currency.
    * - ``suffix``
      - string
      - Text to append to the displayed value. For formula columns, this separates display formatting from the underlying numeric value, ensuring proper sorting. For example, ``'suffix' => '%'`` for percentages.

Example: percentage column with suffix
--------------------------------------

Columns that display percentages or other formatted numbers need special handling to sort correctly. If you embed the formatting symbol directly in the formula using ``CONCAT``, the column sorts alphabetically as text rather than numerically, producing incorrect ordering like ``1%``, ``27%``, ``3%`` instead of ``1%``, ``3%``, ``27%``.

To keep the underlying value numeric for proper sorting while still displaying the formatted result, use ``formula`` to compute the numeric value and ``suffix`` or ``prefix`` to add the display formatting:

.. code-block:: php

    'read_ratio' => [
        'alias'   => 'read_ratio',
        'label'   => 'mautic.report.read_ratio',
        'type'    => 'string',
        'formula' => 'ROUND((' . $prefix . 'read_count/' . $prefix . 'sent_count)*100)',
        'suffix'  => '%',
    ],

Filter definition
=================

Filters are optional. If you don't define them, the system uses the column definitions. However, filters can offer additional options, such as dropdown lists.

Additional filter keys include:

.. list-table::
    :widths: 20 20 60
    :header-rows: 1

    * - Key
      - Type
      - Description
    * - ``list``
      - array
      - Used when ``type`` is select for a filter. Provides the dropdown options for a select input. Format should be ``value => label``.
    * - ``operators``
      - array
      - Custom list of operators to allow for this filter.
      
        See the ``OPERATORS`` constant in the :xref:`MauticReportBuilder` class for examples.

.. vale off

Generating the QueryBuilder
===========================

.. vale on

Mautic dispatches the ``ReportGeneratorEvent`` event when it generates and displays a Report. Use this event to define the QueryBuilder object that generates the table data.

* Use ``$event->checkContext()`` to determine if the requested report belongs to the subscriber.
* Use Doctrine's DBAL layer QueryBuilder by obtaining it via ``$qb = $event->getQueryBuilder();``.

The ``ReportGeneratorEvent`` class provides several helper functions to append joins for common relationships such as Categories, Contacts, and IP addresses. Refer to the :xref:`Mautic ReportGeneratorEvent` class for more details.

Providing custom filter conditions
==================================

Mautic builds the SQL condition for each Report filter from the filter's column, operator, and value. When a filter needs different SQL - for example, a nested query against a table that the Report doesn't join - your Plugin can supply the condition itself.

Mautic dispatches ``\Mautic\ReportBundle\Event\ReportFilterConditionEvent`` for each filter it applies to a Report. Mautic uses the event's class name as the event name, so subscribe with ``ReportFilterConditionEvent::class``. The event provides these methods:

* ``checkContext()`` - checks whether the Report uses your Plugin's context.
* ``getFilter()`` - returns the filter as saved on the Report, with keys such as ``column``, ``condition`` for the operator, ``value``, and ``glue``.
* ``getFilterDefinition()`` - returns the filter's definition from the ``ReportBuilderEvent`` event.
* ``getQueryBuilder()`` - returns the Report's QueryBuilder, for example to bind the filter value as a parameter.
* ``setCondition()`` - sets the condition as a SQL string or a Doctrine ``CompositeExpression``. Mautic uses it instead of the default condition and stops propagating the event to other listeners.

Mautic combines your condition with the Report's other filters according to each filter's ``glue`` value, ``and`` or ``or``, the same way it combines default conditions. If no listener sets a condition, Mautic builds the default condition.

Mautic also dispatches the event for filters on the ``tag`` and ``dnc_preferences`` columns, so your condition can replace their built-in conditions. Mautic skips a filter without a value and doesn't dispatch the event for it, unless the operator is ``empty``, ``notEmpty``, or ``neq``.

.. code-block:: php

   <?php
   // plugins\HelloWorldBundle\EventListener\ReportFilterSubscriber

   declare(strict_types=1);

   namespace MauticPlugin\HelloWorldBundle\EventListener;

   use Mautic\ReportBundle\Event\ReportFilterConditionEvent;
   use Symfony\Component\EventDispatcher\EventSubscriberInterface;

   final class ReportFilterSubscriber implements EventSubscriberInterface
   {
      public static function getSubscribedEvents(): array
      {
         return [
               ReportFilterConditionEvent::class => ['onReportFilterCondition', 0],
         ];
      }

      public function onReportFilterCondition(ReportFilterConditionEvent $event): void
      {
         $filter = $event->getFilter();

         if (!$event->checkContext('worlds') || 'w.moon' !== $filter['column']) {
               return;
         }

         $qb = $event->getQueryBuilder();

         // A select filter offers the eq and neq operators
         $operator = 'neq' === $filter['condition'] ? 'NOT IN' : 'IN';

         $event->setCondition(sprintf(
               'w.id %s (SELECT world_id FROM %sworld_moons WHERE moon = %s)',
               $operator,
               MAUTIC_TABLE_PREFIX,
               $qb->createNamedParameter($filter['value'])
         ));
      }
   }

This example handles the ``w.moon`` filter that the ``ReportBuilderEvent`` example registers. Because the condition replaces the default one, it must handle each operator the filter offers. By default, select filters offer ``eq`` and ``neq``, so the example uses ``IN`` or ``NOT IN``.

Bind filter values with ``createNamedParameter()`` rather than concatenating them into the SQL string, because Report Users enter those values.

Generating graphs
=================

Mautic dispatches the ``ReportGraphEvent`` event to generate graphs for a Report. Use this event to define the visual data representation.

* Verify the Report context with ``$event->checkContext()``.
* Clone the base ``QueryBuilder`` to safely manipulate queries for multiple graphs.
* Use the ``LineChart`` and ``ChartQuery`` classes to generate and render graph data.

For supported chart types and options, refer to the ``ChartQuery`` and ``LineChart`` helper classes - located in the :xref:`Mautic CoreBundle Chart Helpers` namespace.

.. vale off

Modifying Report data
=====================

.. vale on

Mautic dispatches ``\Mautic\ReportBundle\Event\ReportDataEvent`` after it loads a Report's table data and before it displays or exports it. Use this event to change the rows, for example to format values or to remove personal data. Subscribe with ``ReportDataEvent::class``. The event provides these methods:

* ``checkContext()`` - checks whether the Report uses your Plugin's context.
* ``getData()`` - returns the rows as an array of associative arrays, keyed by column alias.
* ``setData()`` - replaces the rows that Mautic displays or exports.
* ``getOptions()`` - returns the options Mautic used to load the data, with keys such as ``columns``, ``dateFrom``, ``dateTo``, and ``isExport``.
* ``getTotalResults()`` - returns the total number of rows in the Report.

The ``isExport`` option is ``true`` when Mautic loads the data for a CSV, Excel, or HTML export, or for a scheduled Report export. It's ``false`` when Mautic displays the Report and when the REST API returns it through the :ref:`Get Report endpoint <rest_api/reports:Get report>`. Use it to change data only in exported files.

.. code-block:: php

   <?php
   // plugins\HelloWorldBundle\EventListener\ReportDataSubscriber

   declare(strict_types=1);

   namespace MauticPlugin\HelloWorldBundle\EventListener;

   use Mautic\ReportBundle\Event\ReportDataEvent;
   use Symfony\Component\EventDispatcher\EventSubscriberInterface;

   final class ReportDataSubscriber implements EventSubscriberInterface
   {
      public static function getSubscribedEvents(): array
      {
         return [
               ReportDataEvent::class => ['onReportData', 0],
         ];
      }

      public function onReportData(ReportDataEvent $event): void
      {
         if (!$event->checkContext('leads') || !$event->getOptions()['isExport']) {
               return;
         }

         // Mask Contact email addresses in exported files only
         $event->setData(array_map(
               static function (array $row): array {
                  if (isset($row['email'])) {
                     $row['email'] = '***';
                  }

                  return $row;
               },
               $event->getData()
         ));
      }
   }

Mautic loads CSV exports and scheduled Reports in batches, so it dispatches the event once for each batch.
