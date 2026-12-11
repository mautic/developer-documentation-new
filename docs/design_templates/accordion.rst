Accordion component
###################

Introduction
************

The Accordion Component allows developers to create collapsible sections within their Mautic templates. This Component is useful for organizing content into expandable and collapsible panels, enhancing the User experience by making large amounts of content more manageable.


Template structure
******************

The ``accordion.html.twig`` template defines this accordion component. The template employs a list structure ``<ul>`` where each item ``<li>`` represents an accordion panel. Each panel consists of a heading and a collapsible content section.

Key features
============

- Clicking on the heading expands or collapses each accordion item.
- The component includes ARIA attributes to improve accessibility.
- You can customize the content of each accordion panel using Twig variables.

Applying the accordion component
================================

To use the accordion component, include it in your template and pass the necessary data.

Define the content you want to include in the accordion. For example, if you want to include a group of UTM tags fields, you can define the content as follows:

.. code-block:: twig

   {% set utmTagsContent %}
       {% for i, utmTag in form.utmTags %}
           {{ form_row(utmTag) }}
       {% endfor %}
   {% endset %}

.. vale off

.. note::
   For instance, you can loop over Form fields or any other data to generate the content dynamically.

.. vale on

Include the ``accordion.html.twig`` template in your main template and pass an array of items. Each item should have:

- ``id``: a unique identifier.
- ``heading``: the heading of the accordion item.
- ``paddingInline``: optional boolean to control padding within the content. Defaults to true if not defined.
- ``content``: the content displays when the item expands.

To set the ``id`` of the accordion's ``<ul>`` element, pass an ``id`` option next to ``items``. It defaults to ``accordion``. Give each accordion in a template its own ``id``, because expanding an item collapses the other items in the accordion with that ``id``.

Example:

.. code-block:: twig

   {% include '@MauticCore/Helper/accordion.html.twig' with {
       'items': [
           {
               'id': 'UTM',
               'heading': 'mautic.email.utm_tags',
               'paddingInline': false,
               'content': utmTagsContent,
           }
       ]
   } %}

While defining a ``set`` block separately isn't strictly necessary, it can be helpful to ensure that operations relying on Twig functions keep working correctly. The ``set`` block allows you to predefine complex content or operations, making your template cleaner and more maintainable.

Example without the ``set`` block
---------------------------------

If your content is simple, you can directly include it within the ``items`` array without using a ``set`` block. Here's an example:

.. code-block:: twig

   {% include '@MauticCore/Helper/accordion.html.twig' with {
       'items': [
           {
               'id': 'Example',
               'heading': 'Example Title',
               'paddingInline': true,
               'content': '<p>This is a simple content example.</p>',
           }
       ]
   } %}

This flexibility allows you to choose the best approach based on each case.

Automatic CSS handling
======================

When using the Component, all necessary CSS styles are automatically handled for you. This means that the Component comes pre-styled with classes such as ``accordion-heading``, ``accordion-wrapper``, and ``accordion-content``, ensuring a consistent and visually appealing appearance out of the box.

- The Component includes predefined CSS classes that manage the layout, spacing, and interactive elements of the accordion.
- You don't need to add any extra CSS to make the accordion function and look visually appealing.
- It uses the existing Bootstrap function for collapsing panels.
- Avoid overriding these classes in your own CSS.

The design of the accordion makes it easy to implement, with all essential CSS styles already in place. This allows you to focus on integrating and using the component without worrying about additional styling.

Complete example
================

Here is a complete example that demonstrates how to use the accordion Component in a Mautic template:

.. code-block:: twig

   {% set utmTagsContent %}
       {% for i, utmTag in form.utmTags %}
           {{ form_row(utmTag) }}
       {% endfor %}
   {% endset %}

   {% include '@MauticCore/Helper/accordion.html.twig' with {
       'items': [
           {
               'id': 'UTM',
               'heading': 'mautic.email.utm_tags',
               'paddingInline': false,
               'content': utmTagsContent,
           }
       ]
   } %}

For more complex structures, with dozens of accordion items, you might prefer to copy the structure and build something unique, but the best approach would be to place each content under a set block.