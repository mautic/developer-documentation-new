.. vale Mautic.FeatureList = NO

Lead space template
###################

The ``lead-space.html.twig`` template renders a lead space, a wide banner with a heading, a short description, call-to-action buttons, and a background image.

.. vale Mautic.FeatureList = YES

Use the banner to introduce a view or highlight a next step without adding more controls to the view itself. For example, the Contacts list shows a banner when no identified Contacts exist yet. The Webhooks and API Credentials lists show one at the top of the list once at least one item exists.

On large screens, the image fills the banner behind the content. A gradient in the banner's background color can fade from the text side into the image so the text stays readable. On smaller screens, the image moves below the content.

Including the template
**********************

Include ``@MauticCore/Components/lead-space.html.twig`` and pass a ``variant`` and a ``heading``.

.. code-block:: twig

   {{ include('@MauticCore/Components/lead-space.html.twig', {
       variant: 'medium',
       heading: 'plugin.helloworld.leadspace.heading',
       description: 'plugin.helloworld.leadspace.description',
       media: {
           src: 'plugins/HelloWorldBundle/Assets/images/leadspace.jpg',
           alt: 'plugin.helloworld.leadspace.image_alt'
       },
       gradientStyleScheme: 'with-gradient',
       gradientStyleSchemeColor: '#ebe7f0',
       buttons: [
           {
               label: 'plugin.helloworld.world.new',
               icon: 'ri-add-line',
               href: path('helloworld_world_action', {objectAction: 'new'}),
               attributes: {'data-toggle': 'ajax'}
           }
       ]
   }) }}

The template passes ``heading``, ``description``, and ``media.alt`` through the ``trans`` filter, so pass translation keys rather than translated text. To show a heading that isn't a translation key, such as a name from your own data, set ``translateHeading`` to ``false``. The template wraps the banner in its own ``row`` and ``col-xs-12`` elements, so it spans the full width of its container.

Template options
================

You must set ``variant`` and ``heading``. All other options are optional.

.. list-table::
    :header-rows: 1
    :widths: 20 15 15 50

    * - Option
      - Type
      - Default
      - Description
    * - ``variant``
      - string
      - None
      - The height of the banner. On large screens, ``super`` is at least 640 pixels tall, ``tall`` is at least 560 pixels, ``medium`` is at least 480 pixels, and ``short`` is at least 320 pixels. The ``short`` variant uses a smaller heading and shows only the heading and ``tags``, without the description or buttons.
    * - ``heading``
      - string
      - None
      - The translation key for the heading, or the heading text when ``translateHeading`` is ``false``.
    * - ``translateHeading``
      - boolean
      - ``true``
      - Set to ``false`` to show ``heading`` unchanged instead of passing it through the ``trans`` filter. Twig still escapes the text. This option doesn't affect ``description`` or ``media.alt``.
    * - ``headingTag``
      - string
      - ``h2``
      - The heading element. Set it to ``h1`` when the banner holds the main heading of the view. The template uses ``h2`` for any other value.
    * - ``description``
      - string
      - None
      - The translation key for the text below the heading.
    * - ``buttons``
      - array
      - None
      - The call-to-action buttons. Each button takes the keys of the ``@MauticCore/Helper/button.html.twig`` template, such as ``label``, ``icon``, ``href``, ``onclick``, and ``attributes``. The template removes ``null`` entries, so you can add a button conditionally with a ternary expression. The first button is a primary button and the others are tertiary buttons. All buttons are large and wide, and the template overrides any ``variant``, ``size``, or ``wide`` key you set.
    * - ``media``
      - object
      - None
      - The background image. Set ``src`` to the image path, which the template passes to Twig's ``asset()`` function. Set ``alt`` to a translation key for the image's alternative text. Leave ``alt`` out when the image is decorative, and the template renders an empty ``alt`` attribute. Set ``referrerPolicy`` to ``no-referrer`` to stop the browser from sending a ``Referer`` header when it loads the image, for example from a third-party host. The template ignores any other ``referrerPolicy`` value.
    * - ``gradientStyleScheme``
      - string
      - None
      - Set to ``with-gradient`` to draw a gradient from the banner's background color into the image on large screens. With the gradient, the image covers the right three quarters of the banner instead of all of it.
    * - ``gradientStyleSchemeColor``
      - string
      - None
      - The banner's background color and the color of the gradient, as a three-digit or six-digit hex color that starts with ``#``, such as ``#812407`` or ``#fff``. Unlike the ``contrast_color()`` function, this option doesn't accept a value without the ``#``. When you don't set it, or the value isn't a valid hex color, such as ``812407``, the banner uses the Theme's layer color. When you set it, the heading, the description, and the tertiary buttons use black or white text, whichever contrasts more with this color.
    * - ``tags``
      - array
      - None
      - Tags to show at the top of the banner, before the heading. Each tag takes the keys of the ``@MauticCore/Helper/_tag.html.twig`` template, such as ``label`` and ``color``.

Choosing a text color for a background
**************************************

The template picks its text color with the ``contrast_color()`` Twig function, which you can also call in your own templates. Pass a three-digit or six-digit hex color. The ``#`` is optional. The function returns ``black`` or ``white``, whichever has the higher contrast ratio with that color. It returns ``black`` for a value that isn't a valid hex color.

.. code-block:: twig

   <div style="background-color: #812407; color: {{ contrast_color('#812407') }};">
       {{ 'plugin.helloworld.banner'|trans }}
   </div>

In this example, the function returns ``white``.
