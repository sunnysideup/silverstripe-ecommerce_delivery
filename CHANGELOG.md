# Changelog

## [Unreleased] — from 9c40ec3 to 42f7ddd (2026-11-29)

### Added
- Custom product lists (from the custom product lists module) can now be linked to delivery options, so a list can be used to mark products as unavailable for particular delivery options.

### Changed
- Delivery option availability now checks the current list of "unavailable" products directly rather than relying on a stored, pre-computed copy. Changes to that list take effect straight away.
- The delivery explanation link shown with the selected option is now wrapped around the option name, opens in a new tab and uses an absolute URL. The wrapper's HTML id was replaced by the class `delivery-explanation-link`.
- CMS wording on products and delivery options is clearer about the difference between "excluded from delivery costs" (the option can be used, but is not charged) and "unavailable" (the option cannot be used with the product).
- Product CMS fields: the "Unavailable Delivery Options" and "Excluded from Delivery Costs" checkboxes now list delivery options, while "Additional" lists additional-cost items. Previously all three listed the same items.
- Dependencies in `composer.json` are pinned to `5.x-dev` for the ecommerce and dataobjectsorter modules; code tidied for lint and static analysis.

### Removed
- The stored "unavailable delivery products" cached list field on delivery options, and its read-only CMS display.

### Fixed
- Corrected which options appear in the product delivery CMS fields.
- Safer check for the existence of static variables, and better delivery information displayed.
- The delivery modifier's serialisation method now explicitly returns null when there is no option.

### Dependencies
- `sunnysideup/ecommerce`: `*` -> `5.x-dev`
- `sunnysideup/dataobjectsorter`: `*` -> `5.x-dev`
- No major version bumps beyond this constraint tightening.

### ⚠️ Review carefully
- Database schema change: the `UnavailableDeliveryCachedList` column is removed from delivery options; run `dev/build`. Code or templates elsewhere that read this field will break.
- New `has_many` relation on `CustomProductList` requires the custom product lists module and a `dev/build`.
- Dependency constraints now require 5.x-dev versions of the ecommerce modules, which may block installs on other versions.
- Delivery availability and charging logic was touched (availability query now live, explanation link markup changed); check checkout and any custom CSS/JS relying on the old element id.


To save time and speed up development, we do not maintain a change log.

Please see commit log on github for changes or contact Sunny Side Up for more information.
