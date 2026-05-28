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

### [32773](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=32773) Have the ability to have more than 1 Fast Add framework

This enhancement adds the ability for libraries to use multiple bibliographic frameworks for Fast add.

Administrators with the manage_marc_frameworks permission can now enable MARC bibliographic frameworks to be used as Fast add frameworks.

Library staff with the fast_cataloging permission will be able to create and edit Fast add enabled bibliographic records. They will be able to create items for Fast add enabled records and edit the attached items if allowed by library or library group.

A Fast add badge will be displayed in the details of Fast add enabled bibliographic records.

### [39418](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39418) Add authorized value lists for MARC21 RDA Carrier, Content, and Media Vocabularies

This enhancement adds authorized value lists for use in MARC21 tags 336 – Content Type, 337 – Media Type, and 338 – Carrier Type, subfields $a and $b. Note: Manual updates are required to your frameworks to link the subfields to the authorized value lists.

The six new authorized value lists:

* RDACARRIER
* RDACARRIER_CODE
* RDACONTENT
* RDACONTENT_CODE
* RDAMEDIA
* RDAMEDIA_CODE

### [40031](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40031) Creation of a new MARC modification template should redirect to have the template ID in the URL

This updates the URL when adding a new MARC modification template (Cataloging > Batch editing > MARC modification templates). It adds the template ID to the URL so that you can directly link to the template.

Previously, you had to click Edit actions from the list of templates, and couldn’t directly link to the template to see the actions:
* Previous URL after adding a template: STAFF-INTERFACE-URL/cgi-bin/koha/tools/marc_modification_templates.pl
* New URL after adding a template: STAFF-INTERFACE-URL/cgi-bin/koha/tools/marc_modification_templates.pl?template_id=(template_id)&op=select_template

### [40154](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40154) Deleting an item does not warn about an item level hold

Sponsored by Koha-Suomi Oy

### [40584](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40584) When AutoControlNumber is activated, do not show 001 in Advanced Editor

### [40633](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40633) Add keyboard shortcut to advanced cataloging editor for fixed length field plugins

This enhancement adds a keyboard shortcut to the advanced cataloging editor to open the value builder plugins for the MARC leader, 006, 007, and 008 fields. This shortcut defaults to Control-Shift-H but can be customized as desired.

### [40841](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40841) Limit z39.50 targets to specific libraries

This enhancement adds the option to limit the Z3950/SRU targets to specific libraries.

Within larger systems, catalogers at individual library may have different z39.50 targets that they prefer to use or are allowed access to.

### [41060](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41060) Add a value_builder to check if ISSN is valid

This enhancement adds a new cataloging plugin (value builder) for validating ISSNs. If you enter an invalid ISSN, a browser pop-up window warns that the ISSN is invalid, but you can ignore this (the field is highlighted in yellow) and still save the record.For new installations, the validate_issn.pl plugin is added to the bibliographic frameworks by default for 022$a (MARC21) or 011$a (UNIMARC).For existing installations, update your frameworks manually.

### [41170](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41170) Highlight previously edited item on add items page

This patch adds highlighting of the most recently edited/added item on the ‘add items page’. The feature allows catalogers to identify recent item and confirm their edits or compare to other items in the catalog.

### [41902](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41902) Allow configuration of bibliographic information to be shown on new record duplicate check

This enhancement adds a way to display more bibliographic information when Koha suspects a newly-created bibliographic record may be a duplicate of an existing record. This is done through “Tools” > “Additional content” > “Record display customizations”, using the new display location of StaffDuplicateCheckPage. Information to be displayed is defined in TemplateToolkit and styled with HTML. Available data includes the contents of the biblio table and the full MARC record.

## Lainaus ja palautus

### [7376](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=7376) Transfer limits should be checked at check-in

This patch introduces new controls to prevent a check-in at a library where transfer rules would forbid the item transfer back to this item’s home/issuing library.

For items set to ‘float’ transfer rules are not set as the check-in would not trigger a transfer.

### [16131](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=16131) Error messages for library transfers show with bullet points

When transferring items (Circulation > Transfers > Transfer), any error messages are shown as a bulleted list in one alert box.

If there is only one error, it looks a bit odd having a bulleted list with only one item.

With this enhancement, each error message is now shown in its own alert box.

### [23415](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=23415) Notify patron fines when renewing

It was possible to renew items for patrons who had fines over the accepted limit on the renew item page or from their list of checkouts.

This enhancement adds a new system preference, AllowFineOverrideRenewing, to allow staff to renew items for patrons with fines greater than value in FineNoRenewal (previously OPACFineNoRenewals).

New features

New system preference AllowFineOverrideRenewing. It allows staff to renew items for patrons whose fines are over the amount set in the FineNoRenewals system preference. Otherwise, renewing is prevented. If renewing items is allowed, staff are still required to confirm if they really want to renew items for the patron.

Changes made to system preferences and API endpoints

* These system preferences were renamed as they are now also used in the staff interface (not just the OPAC):
  * OPACFineNoRenewals was renamed FineNoRenewal.
  * OPACFineNoRenewalsIncludeCredits was renamed FineNoRenewalsIncludeCredits.
  * OPACFineNoRenewalsBlockAutoRenew was renamed FineNoRenewalsBlockAutoRenew.
  * Adds support to the REST API renewal endpoints for the AllowFineOverrideRenewing functionality.

Important notes

* There were several places in the code where the auto-renewal error code was written as “auto_too_much_oweing” instead of “auto_too_much_owing”.
* The same typo was also present in example notices templates, and possibly in notice templates saved in the database.
* The typo is automatically fixed with a database update.

Sponsored by Koha-Suomi Oy and OpenFifth

### [26993](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=26993) Allow StoreLastBorrower to retain a locally-defined number of previous borrowers

This enhancement expands the StoreLastBorrower system preference to allow for the retention of a locally defined number of previous borrowers for a given item. This enhancement also introduces a mechanism that will delete any extra borrowers stored in the items_last_borrower table that exceed the number set in the StoreLastBorrower system preference.

### [28530](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=28530) Allow configuration of floating limits by item type

This enhancement adds the ability to define and enforce a maximum number of items per item type to be held at each library when items are allowed to float. This feature is enabled with the UseLibraryFloatLimits system preference. Float limits are defined within Administration. Items checked in at a library that has met its float limit for that item type will be transferred to the branch with the lowest ratio of held items to allowed items.

### [32682](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=32682) Add permission for viewing patron reading history

This enhancement adds a new permission for viewing parton’s reading history. ( view_checkout_history )

Now when intranetreadinghistory is enabled staff must also have the specific ‘view_checkout_history’ permission in order to view a patron’s reading history. With intranetreadinghistory turned off the no users are able to view patron’s reading history.[32682](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=32682) Add permission for viewing patron reading history

This enhancement adds a new permission for viewing parton’s reading history. ( view_checkout_history )
Now when intranetreadinghistory is enabled staff must also have the specific ‘view_checkout_history’ permission in order to view a patron’s reading history. With intranetreadinghistory turned off the no users are able to view patron’s reading history.

### [40364](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40364) Add permission for viewing patron holds history

This enhancement adds a new permission for viewing parton’s hold history. ( view_holds_history )

Now when IntranetReadingHistoryHolds is enabled staff must also have the specific ‘view_holds_history’ permission in order to view a patron’s hold history. With IntranetReadingHistoryHolds turned off the no users are able to view patron’s hold history.

### [37966](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37966) When overriding a hold to renew a book the due date becomes “now” if not specified

### [39802](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39802) Add CircControl equivalent system preference for lost item fees and actions

This enhancement adds a new system preference: LostChargesControl which is used to determine the branch that is used to look up the circulation rule for charging lost fees when an item is marked lost.

Choices are:
* library the item is from (follows HomeOrHolding)
* library the patron is from
* library you are logged in at

Currently this is only used by the longoverdue cronjob. Selecting “library you are logged in at” will cause the cronjob to cancel as there is no branch – this mimics current behavior, but is more verbose.

### [41134](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41134) Add table settings to transfers[41134]

This enhancement adds standard table settings to the transfers table (Circulation > Transfers > Transfer). This includes options to change the columns shown, export data, and to configure the default table settings.