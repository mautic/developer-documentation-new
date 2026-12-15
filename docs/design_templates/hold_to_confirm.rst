Hold-to-confirm template
########################

The ``hold-to-confirm.html.twig`` template renders a button that runs its action only after the User presses and holds it, or confirms the action in a dialog. Use it for actions that are hard to undo, such as deleting or resetting data, so a stray click doesn't trigger them.

While the User holds the button, a progress ring fills around its icon. When the ring is full, the button shows a checkmark and its confirmed label, and then returns to its original state. Users can hold the button with a pointer, such as a mouse or a finger, or with the Space or Enter key. Lifting the pointer, moving it off the button, or moving focus away before the ring fills cancels the hold. A short click or tap does nothing.

Users who can't do a timed hold, such as Users of screen readers, voice control, or switch devices, confirm the action in a dialog instead. Mautic opens a confirmation dialog when the User releases Space or Enter before the ring fills, or activates the button through assistive technology. Clicking the confirm button in the dialog completes the action the same way a full hold does.

Browsers set to reduce motion don't animate the ring. The hold still takes the full duration.

Including the template
**********************

Include ``@MauticCore/Components/hold-to-confirm.html.twig`` with the ``only`` keyword, and set ``action`` to the function that runs when the User confirms. This example renders the **Restart all dismissed tips** button and its hint in the User's **Account** settings.

.. code-block:: twig

   {% include '@MauticCore/Components/hold-to-confirm.html.twig' with {
       id: 'reset-dismissed-tips',
       label: 'mautic.user.config.title.experience_and_learning.reset_dismissed',
       confirmedLabel: 'mautic.user.config.title.experience_and_learning.tips_restarted',
       variant: 'danger',
       size: 'sm',
       icon: 'ri-refresh-line',
       action: 'resetDismissedElements',
   } only %}
   <div class="form-text">{{ 'mautic.core.hold_to_confirm.hint'|trans }}</div>

Add a visible hint below the button so Users know to press and hold it, because the template doesn't render one. The example uses the ``mautic.core.hold_to_confirm.hint`` translation key, which reads 'Press and hold to confirm.'

Without ``only``, Twig also passes every variable of the including template to the Component. The Component reads its options, such as ``action``, ``size``, and ``id``, from those variables, so a parent variable with the same name overrides the option's default. With ``only``, the Component receives just the variables you pass.

The template passes ``label`` and ``confirmedLabel`` through Twig's ``trans`` filter, so you can pass translation keys or plain strings. It builds the button's ``aria-label`` from the label and the hold duration, for example 'Restart all dismissed tips. Press and hold for 1.2 seconds to confirm', and announces the confirmed label to screen readers.

Running the action
******************

Set ``action`` to the name of a function on the global ``Mautic`` object. When the User completes the hold or confirms the action in the dialog, the Component calls that function with no arguments. Don't run the action from a click handler on the button, because a click fires before the User confirms.

.. code-block:: javascript

   Mautic.helloWorldReset = function () {
       if (!Mautic.helloWorldCanReset()) {
           return false;
       }

       Mautic.helloWorldClearData();
   };

The Component then shows the result on the button:

* When the function returns anything other than ``false``, the button shows its confirmed label and a checkmark.
* When the function returns ``false`` or throws an error, the button shows 'Something went wrong' instead of the confirmed label.

The Component doesn't catch an error the function throws. The button shows its error state, and then the error still propagates. Catch errors inside the function when you need to handle them.

The Component reads the return value as soon as the function returns, so return ``false`` before any asynchronous work. A function that returns a Promise, such as an ``async`` function, counts as a success even if the Promise rejects later.

The Component also dispatches a bubbling event on its wrapper element, which has the ``data-component="hold-to-confirm"`` attribute:

* ``mautic:hold-to-confirm:confirm`` after a successful action, or after a confirmed hold when you don't set ``action``.
* ``mautic:hold-to-confirm:error`` after a failed action.

Listen for these events when other code needs to react to the result. The ``id`` option sets the ``id`` of the ``<button>`` inside the wrapper, so find the wrapper with ``closest()``.

.. code-block:: javascript

   mQuery('#helloworld-reset').closest('[data-component="hold-to-confirm"]')
       .on('mautic:hold-to-confirm:confirm', function () {
           Mautic.helloWorldRefreshStats();
       });

Mautic sets up hold-to-confirm buttons when it first loads and each time ``Mautic.onPageLoad()`` runs. Mautic calls ``Mautic.onPageLoad()`` after it loads content with AJAX, such as when the User opens another screen or a modal. It doesn't set up a button that other code inserts into the DOM. When your code inserts a button itself, call ``Mautic.onPageLoad()`` with a selector for the container that holds the new content.

Template options
================

All options are optional.

.. list-table::
    :header-rows: 1
    :widths: 20 10 20 50

    * - Option
      - Type
      - Default
      - Description
    * - ``action``
      - string
      - None
      - The name of the function on the ``Mautic`` object that runs when the User confirms, such as ``resetDismissedElements``. When you don't set it, the Component only dispatches its events.
    * - ``id``
      - string
      - None
      - The ``id`` attribute of the ``<button>``.
    * - ``label``
      - string
      - 'Hold to delete'
      - The button text, or a translation key.
    * - ``confirmedLabel``
      - string
      - 'Confirmed'
      - The text the button shows after the User completes the hold, or a translation key.
    * - ``variant``
      - string
      - ``danger``
      - Set to ``danger`` for a destructive action, which adds the ``btn-danger`` class, or ``neutral`` for any other action. The template also accepts ``destructive`` as another name for ``danger``, and uses ``danger`` for any other value.
    * - ``size``
      - string
      - ``md``
      - The button size, ``sm``, ``md``, or ``lg``. The template uses ``md`` for any other value.
    * - ``icon``
      - string
      - ``ri-delete-bin-line``
      - The CSS class of the Remix Icon inside the progress ring.
    * - ``duration``
      - integer
      - ``1200``
      - How long, in milliseconds, the User must hold the button.
    * - ``resetDelay``
      - integer
      - ``1500``
      - How long, in milliseconds, the button shows its confirmed state before it returns to its original state. Set to ``0`` to keep the confirmed state.
    * - ``className``
      - string
      - None
      - Extra CSS classes for the ``<button>``.
    * - ``disabled``
      - boolean
      - ``false``
      - Set to ``true`` to add the ``disabled`` attribute to the ``<button>``.
