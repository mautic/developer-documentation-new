Search input template
#####################

The ``search-input.html.twig`` template renders a search field in Mautic's style. Use it when your template needs a search box, so it looks and behaves like the search boxes on Mautic's own list views.

The field shows a search icon and a clear button. The clear button appears when the field has a value and empties the field when the User clicks it. The template wraps the field in an element with ``role="search"`` and gives the field a label. Screen readers announce the label even when it isn't visible.

Search boxes in list toolbars
*****************************

Mautic's list toolbar template, ``@MauticCore/Helper/list_toolbar.html.twig``, already renders its search box with the Search input Component. When your Plugin's list view includes the toolbar with ``searchValue``, you don't need to include the template yourself.

Pass ``searchPlaceholder`` with a translation key that names what the list contains. Mautic's own lists use texts such as 'Search contacts' and 'Search emails'. The toolbar uses the text as the field's placeholder and as its label for screen readers. Without ``searchPlaceholder``, the field shows 'Search'.

.. code-block:: twig

   {{ include('@MauticCore/Helper/list_toolbar.html.twig', {
       'searchValue': searchValue,
       'searchPlaceholder': 'plugin.helloworld.world.search.placeholder',
       'action': currentRoute
   }) }}

Define the key in your Plugin's ``Translations/en_US/messages.ini`` file.

.. code-block:: ini

   plugin.helloworld.world.search.placeholder="Search worlds"

The toolbar's search box filters the list as the User types, and pressing Enter runs the search. When the User clicks the clear button, Mautic empties the field, resets the search scope dropdown to its default option, and reloads the full list.

Including the template
**********************

Include ``@MauticCore/Components/search-input.html.twig`` with the ``only`` keyword, and pass a ``name`` and a ``placeholder``.

.. code-block:: twig

   {% include '@MauticCore/Components/search-input.html.twig' with {
       name: 'helloworld_search',
       placeholder: 'plugin.helloworld.search.placeholder',
       labelText: 'plugin.helloworld.search.label',
       value: app.request.query.get('helloworld_search', '')
   } only %}

Without ``only``, Twig also passes every variable of the including template to the Component. The Component reads its options, such as ``id``, ``size``, and ``variant``, from those variables, so a parent variable with the same name overrides the option's default. With ``only``, the Component receives just the variables you pass.

The template passes ``placeholder``, ``labelText``, and ``closeButtonLabelText`` through Twig's ``trans`` filter, so you can pass translation keys or plain strings.

When the User clicks the clear button, Mautic's JavaScript empties the field and moves focus back to it. What else happens depends on whether the field uses live search, as the list toolbar's search box does:

* Standalone field - Mautic doesn't send a search request. It dispatches ``input`` and ``change`` events on the field. Listen for those events in your JavaScript to update the results when the value changes.
* Live search field - a field with ``data-toggle="livesearch"`` in ``attributes``. Mautic calls ``Mautic.filterList()`` to reload the list without the search term, then dispatches only an ``input`` event on the field.

Template options
================

All options are optional.

.. list-table::
    :header-rows: 1
    :widths: 15 15 15 55

    * - Option
      - Type
      - Default
      - Description
    * - ``name``
      - string
      - ``input``
      - The ``name`` of the ``<input>`` element.
    * - ``id``
      - string
      - Based on ``name``
      - The ``id`` of the ``<input>`` element. The template replaces ``[``, spaces, and periods with ``-`` and removes ``]``. The field's label uses this ``id`` followed by ``-label``.
    * - ``value``
      - string
      - Empty
      - The value the field shows when Mautic renders the view.
    * - ``placeholder``
      - string
      - None
      - The text the field shows when it's empty.
    * - ``labelText``
      - string
      - ``mautic.core.forms.field.search``
      - The label for screen readers. The ``fluid`` variant shows it over the field.
    * - ``variant``
      - string
      - ``default``
      - The layout. See :ref:`Search input variants`.
    * - ``size``
      - string
      - ``md``
      - The height of the field in the ``default`` and ``expandable`` variants. Use ``xs``, ``sm``, ``md``, or ``lg``. The template uses ``md`` for any other value.
    * - ``hasValue``
      - boolean
      - ``true`` when ``value`` isn't empty
      - Whether the clear button shows when Mautic renders the view. After that, the clear button shows whenever the field has a value.
    * - ``disabled``
      - boolean
      - ``false``
      - Set to ``true`` to add the ``disabled`` attribute to the field. The clear button then doesn't respond to clicks.
    * - ``readonly``
      - boolean
      - ``false``
      - Set to ``true`` to make the field read-only. The clear button then doesn't respond to clicks.
    * - ``autoComplete``
      - string
      - ``off``
      - The ``autocomplete`` attribute of the ``<input>`` element.
    * - ``attributes``
      - object
      - Empty
      - Extra HTML attributes for the ``<input>`` element. The template adds a ``class`` value to the field's own classes.
    * - ``wrapperClass``
      - string
      - None
      - Extra CSS classes for the wrapper ``<div>``.
    * - ``closeButtonLabelText``
      - string
      - ``mautic.core.forms.field.clear_search``
      - The label of the clear button for screen readers. The default text is 'Clear search input'.

.. _search input variants:

Search input variants
=====================

Set ``variant`` to choose how the field appears:

* ``default`` - the field with the search icon at its start. The label is visible only to screen readers.
* ``fluid`` - the field with its ``labelText`` shown over it, in a ``form-fluid`` wrapper that matches Mautic's fluid layout for fields.
* ``expandable`` - a search icon button that opens the field. When the User clicks the icon, the field opens and gets focus. Pressing Escape clears the field and closes it, and the field also closes when it loses focus while empty.
