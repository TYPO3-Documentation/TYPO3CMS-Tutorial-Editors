..  include:: /Includes.rst.txt

..  _content-working:

================
Managing content
================

..  youtube:: b-USBqOPD3c

------------

..  image:: /Images/GeneratedScreenshots/ContentElements/ManageContent.png
    :alt: Manage content elements in the TYPO3 backend
    :class: img-thumbnail float-end ms-1 ms-1
    :width: 250
    :zoom: gallery

..  versionchanged:: 14.0
    :changelog: feature-107628-1729026000

    The main module `Web` has been renamed to `Content`.


In TYPO3, working with content happens mostly in the :guilabel:`Content > Layout`
module. Chose the page you want to edit from the page tree.

You can `Hide <https://docs.typo3.org/permalink/t3editors:content-working-hiding>`_.
`Move <https://docs.typo3.org/permalink/t3editors:content-working-moving>`_
or `Copy & paste <https://docs.typo3.org/permalink/t3editors:content-working-copy-paste>`_
content elements using the context menu.

The following screenshot demonstrates how to open the :guilabel:`Content > Page` module:

..  figure:: /Images/GeneratedScreenshots/ContentElements/PageModule.png
    :alt: Screenshot demonstrating the page module and the page tree in the TYPO3 backend
    :zoom: gallery

    Click on :guilabel:`Content > Layout` in the module menu, then choose the page to be managed in the page tree

..  contents:: Table of Content

..  _content-working-overview:

Overview of the Layout module in TYPO3
======================================

..  versionchanged:: 14.0
    :changelog: feature-107628-1729026000

    This module has been renamed from :guilabel:`Web > Pages` to
    :guilabel:`Content > Layout`.

..  figure:: /Images/GeneratedScreenshots/ContentElements/PageModuleOverview.png
    :alt: A column of the Content > Layout module with two content elements,
        numbered from 1 to 5
    :zoom: gallery

Common page icons explained:

1.  Use this icon to edit all the content elements of a column.

2.  Add a new content element to the column at this specific position.

3.  Content element icon. This can provide a visual clue to the type of content
    element. Click to access the context menu for the element (to perform
    actions like *copy*).

4.  Use these buttons to work with the element:

    *   Use the pencil icon to edit the element.
    *   Delete the element.
    *   Open the context menu.

    If you may hide content elements, a button to hide or show the element
    in the frontend appears here as well.

5.  If the buttons are missing you do not have sufficient permission to
    edit the content element in question.

..  _content-working-slide-mode:

Content from the pages above
============================

..  versionadded:: 14.2
    :changelog: feature-108842-1770128495

Some columns show the content of the pages above on the website, such as
the footer, which is the same on many pages. These columns have a blue
badge below their title. Hover over the badge to see what it means.

..  figure:: /Images/GeneratedScreenshots/ContentElements/SlideModeBadge.png
    :alt: The four footer columns of a page in the Content > Layout module,
        with the three kinds of badges, and the tooltip of the first badge
    :zoom: gallery

..  list-table::
    :header-rows: 1
    :widths: 15 85

    *   -   Badge
        -   Meaning

    *   -   ..  image:: /Images/Icons/slide-mode-slide.svg
                :alt: Magnifying glass and sort up icon
        -   The column is empty on this page, so the website shows the
            content of the nearest page above that has some. Add content to
            the column to replace it on this page and the pages below. The
            badge then disappears.

    *   -   ..  image:: /Images/Icons/slide-mode-collect.svg
                :alt: Cart and sort down icon
        -   The content of this page together with the content of all
            pages above, starting with the content of the topmost page and
            ending with the content of this page.

    *   -   ..  image:: /Images/Icons/slide-mode-collect-reverse.svg
                :alt: Cart and sort up icon
        -   The content of this page together with the content of all
            pages above, starting with the content of this page and ending
            with the content of the topmost page.

The pages at the top level of the page tree show no badge, as there is no
page above them.

..  _content-working-hiding:

Hiding content elements
=======================

You can temporarily hide content that should be hidden for a while but will be
needed later. You can also hide a content element while you are still working
on it. Hidden content elements are not visible in the frontend

..  figure:: /Images/GeneratedScreenshots/ContentElements/HideContent.png
    :alt: A content element in the page module is hidden
    :zoom: gallery

    Use the "hide" button to hide a content element. The second content element is hidden and can be unhidden by the same button.

A content element can also be hidden in the "Access" tab of its edit form, its
context menu or the `Content > Layout module <https://docs.typo3.org/permalink/t3editors:using-the-list-module-effectively>`_.

..  _content-working-moving:

Moving content elements
=======================

You can move content elements using drag and drop. You can either drop them
in one of the highlighted areas on the current page or drop them on a different
page within the page tree.

..  figure:: /Images/GeneratedScreenshots/ContentElements/MoveContentElement.png
    :alt: Screenshot of moving a content element via drag and drop in the TYPO3 backend
    :zoom: gallery

    Drop the content element on a page in the page tree to move it to another page

..  _content-working-copy-paste:

Copy and paste content elements
===============================

..  figure:: /Images/GeneratedScreenshots/ContentElements/CopyContent.png
    :alt: The context menu of a content menu in the TYO3 backend
    :zoom: gallery

    Use the context menu of the upper left button of the content element to start copying a content element

..  figure:: /Images/GeneratedScreenshots/ContentElements/PasteContent.png
    :alt: Location of the paste button beside the "Create new content" button
    :zoom: gallery

    Paste the content into the desired location.

You can also copy content elements by pressing :kbd:`Ctrl` during drag and drop.

Copied content is hidden by default and has the text "(copy xx)" appended to its
title. Your integrator can disable this default behaviour:
`disableHideAtCopy <https://docs.typo3.org/permalink/t3tsref:pagetcemaintables-disablehideatcopy>`_
if desired.

..  _content-working-life-search:

Finding content using the live search
=====================================

Use the search button on the top right of the TYPO3 backend or the keyboard
shortcuts :kbd:`Ctrl + K` or :kbd:`Cmd + K` to open the live search.

..  figure:: /Images/GeneratedScreenshots/ContentElements/LiveSearch.png
    :alt: Using the live search to search for content elements
    :zoom: gallery

    Use the arrow button to get more information on the search result

You can then edit the content element containing the text you were searching for.
You can search by keywords, numbers or by frontend page URL.

..  versionchanged:: 14.3.6
    :changelog: important-109787-1730981200

The live search also finds files, by their file name and by their
metadata, such as the title, the description, or the alternative text.
You only see the files of the folders that you have access to. The details
of a file show a preview and its properties, such as the location, the
file size, and the date it was last changed.

..  _content-working-troubleshooting:

Troubleshooting page management
===============================

..  _content-working-troubleshooting-unused:

Unused elements detected on this page
-------------------------------------

Sometimes the following warning is displayed on your page:

..  figure:: /Images/GeneratedScreenshots/ContentElements/UnusedContent.png
    :alt: Warning: Unused elements detected on this page: These elements don't belong to any of the available columns of this page. You should either delete them or move them to existing columns. We highlighted the problematic records for you.
    :zoom: gallery

    Warning that some content elements belong to no valid content area

This commonly happens when you switched the
`Backend layout in the page properties <https://docs.typo3.org/permalink/t3editors:pages-properties-appearance>`_.

It can also happen after imports or updates. "Unused content" is usually not
displayed on the page. You can restore it if it is still needed or delete it if
it is not needed anymore.

The "Unused content" is found at the bottom of the page module. you can move it
via drag an drop to the desired location or delete it if it is not needed anymore.

..  figure:: /Images/GeneratedScreenshots/ContentElements/MoveUnusedContent.png
    :alt: Demonstration of moving unused content back into a normal content area
    :zoom: gallery

..  _content-working-troubleshooting-recycler:

Restore deleted content elements using the Recycler
---------------------------------------------------

If you accidentally delete a content element or even a complete page you can
restore your data using the module :guilabel:`Content > Recycler` if you have
sufficient permissions and it is installed.

..  figure:: /Images/GeneratedScreenshots/ContentElements/RestoreContentRecycler.png
    :alt: Screenshot of the Recycler module in the TYPO3 backend, demonstrating how to restore a deleted content element
    :zoom: gallery

See also :ref:`Recycler manual, For editors <typo3/cms-recycler:for-editors>`.

..  _content-working-troubleshooting-history:

Undo changes using the page history
-----------------------------------

You can use the page history to undo any kind of content changes. If you have
no access to the recycler you can also use it to restore deleted content.

Use the context menu on the page tree and choose "History/Undo".

..  figure:: /Images/GeneratedScreenshots/ContentElements/RestoreContent.png
    :alt: Screenshot of the page history in the TYPO3 backend
    :zoom: gallery

    Use the "Undo" button to undo your changes

In this module you can even see a detailed view on how text or other fields
where changed and who made which changes when.

..  figure:: /Images/GeneratedScreenshots/ContentElements/ContentElementHistoryDifferences.png
    :alt: Screenshot of the page history in the TYPO3 backend
    :zoom: gallery

    Compare the differences. Use the undo button to undo changes.

..  versionadded:: 14.2
    :changelog: feature-95910-1754604644

If the page or the record has translations, the history has a
:guilabel:`Language` menu at the top. Choose a language to see the changes
of that translation. The menu lists only the languages that you may edit.

..  versionadded:: 15.0
    :changelog: feature-110625-1788531965

One save can change several records at once, for example a content element
and its images. To see these changes together, switch on
:guilabel:`Group by operation` next to :guilabel:`Show differences`. TYPO3
stores this setting for your user. It is off by default.

Each group starts with a line that says how many records the operation
changed. This number includes records that the current history does not
show. Click :guilabel:`Undo this operation` to undo all changes of the
operation at once. TYPO3 restores the changed records, deletes the records
that the operation created, and restores the records that it deleted. Changes
that were made to these records after the operation are lost.

..  figure:: /Images/GeneratedScreenshots/ContentElements/HistoryGroupByOperation.png
    :alt: Page history grouped by operation, with a save that changed a content element and its image
    :zoom: gallery

    A content element and its image were changed in a single save operation. Undo
    both at the same time.

..  _content-working-began-editing:

The BE-User 'xxx' began to edit this record x min ago
-----------------------------------------------------

It is not possible in TYPO3 for two editors to work on the same content element
at the same time. The last editor who saves the content element will override
all other changes. You should therefore avoid working on content elements that
another editor is currently working on. These are marked with a warning:

..  figure:: /Images/GeneratedScreenshots/ContentElements/ContentElementEdited.png
    :alt: Warning: The BE-User 'Erika Doe [e.doe]' began to edit this record 1 hour ago.
    :zoom: gallery

    Avoid working on content elements that are currently edited by someone else
