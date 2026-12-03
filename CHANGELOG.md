# Changelog

All notable changes to Nirmal are documented in this file.

Versioning follows [Semantic Versioning](https://semver.org/): MAJOR for breaking changes, MINOR for backward-compatible features, and PATCH for backward-compatible fixes.


## [5.5.0] - 2026-12-03

### Added

- Delivery Note now has a Reference No field, shown as Ref. No. on the Delivery Note Form print.
- Delivery Note Item now has Invoice No and Date fields, shown in the Invoice No / Date / Amount column of the Delivery Note Form print.

### Changed

- Delivery Note Form print now takes the Invoice No and Date from each item's own fields instead of the linked Sales Invoice or Override Sales Invoice No.

### Fixed

- Delivery Note Form print preview no longer stretches the company logo; it now matches the PDF, with more space between the logo and the Ref. No. table.

## [5.4.0] - 2026-10-05

### Changed

- Creating a Sales Order from a Quotation no longer auto-populates the Customer's Purchase Order No and Date from the Quotation's Purchase Enquiry No and Date.

## [5.3.0] - 2026-09-10

### Added

- Quotation, Sales Order, and Sales Invoice can no longer be submitted if the Customer does not have an Email Id.

### Changed

- A Customer can be created without an Email Id again; it will no longer be disabled automatically.

## [5.2.0] - 2026-08-27

### Added

- Customer Quick Entry now requires an Email ID before it can be saved.

### Changed

- A Customer with no Email ID (own, or via its Primary Contact) is no longer blocked from saving. It is saved and automatically disabled with a warning instead, and stays disabled until a Primary Contact with an Email ID is linked and it is enabled manually.

## [5.1.0] - 2026-08-27

### Added

- PDF template export support.

### Fixed

- Minor bug fixes.

## [5.0.1] - 2026-08-26

### Fixed

- Fixed dialog closing behavior.
- Refactored button click handling.

## [5.0.0] - 2026-08-21

### Added

- Added BOM explosion support in quotations.

### Changed

- Removed the obsolete custom field patch.
- Moved the Purchase Enquiry "By" value to comments.
