Legacy Builder
##############

.. warning::

   Mautic no longer includes the Legacy Builder. Refer to the :xref:`Builder documentation` for more information.

Text slots
**********

A Theme can mark a block of editable text with the ``data-slot="text"`` attribute on a ``div`` element:

.. code-block:: html

    <div data-slot="text">
        <a>@JaneDoe</a> has invited you to join Awesome inc!
    </div>

From Mautic 7.1.3, when you open a Landing Page in the GrapesJS Builder, it treats each ``div`` element with ``data-slot="text"`` as a block of text. You can then edit the text inside it in place with the ``CKEditor`` text editor.

Mautic adds this handling only to the Landing Page builder, not to the Email builders.
