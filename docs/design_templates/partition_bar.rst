Partition bar template
######################

The ``partition-bar.html.twig`` template renders a partition bar in Mautic's style. A partition bar splits one horizontal bar into colored parts, one for each item you pass. Each part's width is its item's share of the total. Use it when your template compares a few counts that add up to a whole, so the comparison looks like Mautic's own usage panels. For example, the usage panel of a Segment, Tag, or Email shows how many Campaigns, Forms, and other items use it. Each count links to the matching filtered list.

The template colors the parts with six Theme colors, in this order - interactive, success, warning, error, secondary text, and helper text. A seventh item starts the colors again, so the bar reads best with six items or fewer. When the reader hovers over or focuses on a part or a legend entry, the other parts fade. The parts grow into place when the bar appears. Browsers set to reduce motion show the bar without the animation.

Including the template
**********************

Include ``@MauticCore/Components/partition-bar.html.twig`` with the ``only`` keyword, and pass an ``items`` array. Give each item a ``label`` and a ``value``, and optionally an ``href``.

.. code-block:: twig

   {% include '@MauticCore/Components/partition-bar.html.twig' with {
       items: [
           {
               label: 'plugin.helloworld.contacts.synced'|trans,
               value: 120,
               href: path('mautic_contact_index', {search: 'tag:synced'})
           },
           {
               label: 'plugin.helloworld.contacts.pending'|trans,
               value: 30
           }
       ]
   } only %}

Without ``only``, Twig also passes every variable of the including template to the Component. The Component reads its ``variant`` option from those variables, so a parent variable named ``variant`` overrides the default. With ``only``, the Component receives just the variables you pass.

The template doesn't translate ``label``, so pass it through the ``trans`` filter yourself, as in the example. It escapes ``label``, ``value``, and ``href`` as HTML.

The template leaves out items whose ``value`` is ``0`` or less. When it leaves out every item, it renders nothing, so show your own empty message in that case. Mautic's usage panels show a message that the record isn't in use instead of the bar.

Template options
================

You must set ``items``. The ``variant`` option is optional.

.. list-table::
    :header-rows: 1
    :widths: 15 15 15 55

    * - Option
      - Type
      - Default
      - Description
    * - ``items``
      - array
      - None
      - The items to compare, in the order the bar shows them. Each item is an array with the keys in the next table.
    * - ``variant``
      - string
      - ``legend``
      - Where the bar shows labels and counts. Set it to ``legend``, ``labels``, or ``linked``, as the next section describes. Any other value renders the ``legend`` layout, but the other parts don't fade when the reader hovers over or focuses on a legend entry.

Each item takes these keys:

.. list-table::
    :header-rows: 1
    :widths: 15 15 70

    * - Key
      - Type
      - Description
    * - ``label``
      - string
      - The name of the item, for example the type of record it counts.
    * - ``value``
      - number
      - The item's count. The width of the item's part is its share of the total of all values.
    * - ``href``
      - string
      - Optional. The URL the item links to, such as a list filtered to the records it counts. Without it, the item isn't a link.

Choosing a variant
******************

The variants draw the same bar, but place the labels and counts differently:

* ``legend`` shows a list below the bar. Each list entry has a colored dot, the label, and the count, and links to the item's ``href``. Screen readers skip the bar and read the list. Mautic's usage panels use this variant.
* ``labels`` shows the label and the count below each part. The part and its caption link to the item's ``href`` together. The template cuts long labels short to fit the part and shows the full label when the reader hovers over it.
* ``linked`` shows only the bar. Each part shows its label and count in a tooltip and links to the item's ``href``. Screen readers announce each part's label and count. Use it where space is tight, because the reader sees no counts until they hover over or focus on a part. A part without an ``href`` isn't a link, so readers can't reach it or open its tooltip with the keyboard. Hovering over it doesn't fade the other parts.

For example, to show captions below the parts:

.. code-block:: twig

   {% include '@MauticCore/Components/partition-bar.html.twig' with {
       items: items,
       variant: 'labels'
   } only %}
