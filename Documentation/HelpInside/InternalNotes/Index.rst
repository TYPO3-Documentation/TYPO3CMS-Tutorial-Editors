:navigation-title: Internal Notes

..  include:: /Includes.rst.txt
..  _internal-notes:

===================================
Internal notes in the TYPO3 backend
===================================

..  note::
    Internal notes are an optional feature provided by
    :composer:`typo3/cms-sys-note`. If you do not see the note button or
    notes in your backend, ask your administrator to install this extension
    and grant you the necessary permissions.

Internal notes (also known as system notes) are small reminders or instructions
displayed directly on a page in the
`Page module <https://docs.typo3.org/permalink/t3editors:content-creating>`_
or in the
`List module <https://docs.typo3.org/permalink/t3editors:using-the-list-module-effectively>`_.

You can use them to write notes to yourself or other editors. Administrators
can use them to leave instructions for you as well.

..  figure:: /Images/ManualScreenshots/Page/PageWithSysNote.png
    :alt: Screenshot of a TODO note on the top of the "Page" backend module
    :zoom: gallery

    An internal note displayed on a page. If you have sufficient permissions,
    you can also edit or delete existing notes.


..  _internal-notes-create:

Creating an internal note
=========================

To create a new note:

#.  Select a page in the page tree.
#.  In the top-right toolbar of the module header, click the
    :guilabel:`Create internal note for this page` button:

    ..  figure:: /Images/ManualScreenshots/Page/sys_note_create.png
        :alt: Screenshot demonstrating the location of the "Create internal note" button in the module header
        :zoom: gallery

        The button to create an internal note is located in the top-right toolbar
        of the :guilabel:`Page` and :guilabel:`List` modules.

#.  Enter a :guilabel:`Subject` and your :guilabel:`Message`.
#.  Save the note.

..  tip::
    By default, new notes are displayed at the **bottom** of the page, below
    all content elements or records.

    If you want the note to appear at the **top** of the page, as in the
    screenshot above, set the :guilabel:`Position` field of the note from
    :guilabel:`Bottom` to :guilabel:`Top`.

..  seealso::
    For a detailed description on how to use internal notes, see the
    `System notes manual for editors <https://docs.typo3.org/permalink/typo3/cms-sys-note:for-editors>`_.