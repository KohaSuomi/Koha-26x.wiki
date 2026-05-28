Tiedot poimittu yhteisön Release noteseista

https://koha-community.org/koha-26-05-00-released/

## Tietoa Kohasta -sivu

### [41135](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41135) Convert about page Perl module table to DataTable

This enhancement updates the Perl modules about page to use the standard data table format – this allows for sorting, filtering by required or missing, and searching (More > About Koha > Perl modules).

### [41319](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41319) Link content of ‘Contributing companies and institutions’ to bug sponsors

This enhancement automates the generation of contributing companies and institutions on the about page (About Koha > Koha team), and (where known):
– Links to their website
– Includes the country

## Hankinta

### [38262](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38262) Add additional fields to vendors

This enhancement lets you add and use additional fields for vendors (Administration > Additional parameters > Additional fields > Acquisitions > Vendors)

### [40383](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40383) Modernise the EDIFACT Message display modal

The EDIFACT message viewer has been significantly improved with a new interactive modal interface replacing the previous basic display.

New features:
* Tree view — Collapsible, hierarchical display of EDIFACT interchange structure with segment tagging
* Raw view — Plain-text fallback for direct inspection of message content
* Search — Real-time search with regex support, result count, and previous/next navigation
* Focus mode — Highlights segments relevant to the current context (basket or invoice) when opened from those pages
* JSON download — New ?format=json endpoint on edimsg.pl and download button for programmatic access and debugging; backed by a new to_json() method on Koha::Edifact

## Arkkitehtuuri, sisäiset ja putkityöt

### [20638](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=20638) Add audit logging for API key actions

### [42003](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=42003) Upgrade DataTables from 2.3.4 to 2.3.7 (and FixedHeader to 4.0.6)

This enhancement upgrades the DataTables JavaScript library from version 2.3.4 to 2.3.7.

This brings in upstream fixes and improvements released since 2.3.4, especially version 4.0.6 of the FixedHeader plugin, which fixes a scrolling glitch with sticky headers.

## Kuvailu

### [17387](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=17387) Add an undelete feature for items/biblios

When a bibliographic record or item is deleted in Koha, the data is moved to the
deletedbiblio, deletedbiblioitems, and deleteditems tables rather than being
permanently removed. This new feature exposes those tables through a dedicated staff
interface and REST API, enabling authorised users to restore that data back into the
active catalogue.
New Features

A Restore Deleted Records page is accessible from the Cataloguing module home page, presenting two tables: one for deleted bibliographic records and one for deleted items. Each table displays key identifying information such as biblio ID, title, barcode, and the date the record was deleted. A date range filter in the sidebar allows staff to narrow results by deletion date. Restoring a deleted item whose parent bibliographic record is also deleted will     present a warning modal, prompting the user to restore the bibliographic record first. Restoring a deleted bibliographic record opens a modal listing any associated deleted items, with checkboxes allowing the user to select which items (if any) to restore alongside the bibliographic record. Restored records are automatically re-indexed in the search engine (Zebra / Elasticsearch) upon restoration. Restore actions are written to the action log (RESTORE action for both biblios and items), providing an audit trail. Library group membership is taken into account during permission checks, so staff are only able to restore records within their permitted scope.

New REST API Endpoints

New endpoints have been added to the Koha REST API to support programmatic restoration
of deleted records:

* POST /api/v1/deleteditems/{item_id}/restore — restore a single deleted item
* POST /api/v1/deletedbiblios/{biblio_id}/restore — restore a single deleted bibliographic record
* GET /api/v1/deleteditems — list deleted items (supports embedding associated biblio data and pagination headers)
* GET /api/v1/deletedbiblios — list deleted bibliographic records (supports embedding associated deleted items)

New Permission

A new restore_deleted_records permission has been added as a child of the Cataloguing permissions group. Users must be granted this permission to access the Restore Deleted Records page and to use the restore API endpoints.

Important Notes

Restoration is only possible for records still present in the deleted records tables. Data in related tables (e.g. link tracker, holds history) that was cascade-deleted when the record was removed cannot be recovered by this tool. A restored record will be re-inserted with its original biblio/item ID where possible.

This feature does not constitute a full “soft delete” or undo system — it is a targeted recovery tool for data held in Koha’s existing deleted-record tables.
