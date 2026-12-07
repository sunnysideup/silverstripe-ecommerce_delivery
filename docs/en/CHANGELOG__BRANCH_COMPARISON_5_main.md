# Breaking changes: 5 -> main

Compared: `5` (42f7ddd) -> `main` (71edd78), generated 2026-12-07.

## Summary

`main` targets Silverstripe 6 (framework ^6.3.10, recipe-cms ^6.0, ecommerce `dev-main`). Several classes in this module changed parent class, method names, and the build task API.

## Breaking changes

### PHP

- `ProductDeliveryExtension`, `PickUpOrDeliveryModifierOptionsCountry` and `PickUpOrDeliveryModifierOptionsRegion` now extend `SilverStripe\Core\Extension` instead of `DataExtension`. Code relying on `DataExtension` as a parent (type checks, subclasses calling `DataExtension` methods) may break. Review any subclasses or extension hooks.
- `i18n_plural_name()` was replaced by `plural_name()` in `PickUpOrDeliveryModifierOptions`, `PickUpOrDeliveryModifierOptionsSubTotalBracket`, `PickUpOrDeliveryModifierOptionsWeightBracket` and `PickUpOrDeliveryModifier`. Callers or subclasses using `i18n_plural_name()` must switch to `plural_name()`.
- `EcommerceTaskUpgradePickUpOrDeliveryModifier` (BuildTask) changed:
  - `run($request)` is replaced by `execute(InputInterface, PolyOutput): int`.
  - The `$segment` static is replaced by `$commandName`.
  - `$title` is now a typed property and `$description` a static typed property.
  - Anything calling `run()` or using the old URL segment must be updated. Run it via the CLI `sake` command instead.
- `PickUpOrDeliveryModifier::getModifierForm()` now uses `SilverStripe\Forms\Validation\Validator` instead of `SilverStripe\Forms\Validator`. Overriding code must update its type hint.
- `PickUpOrDeliveryModifier::LiveOptions()` now returns `SilverStripe\Model\List\ArrayList`, replacing `SilverStripe\ORM\ArrayList`. Type checks against the old class will fail.

### Database

- `CountryRegionDeliveryModifier` now has an explicit `table_name` of `CountryRegionDeliveryModifier`. Previously, as a subclass without its own table, it had none, so it used the parent's `PickUpOrDeliveryModifier` table. Existing data may not be found. Run `dev/build` and check that data is migrated (unconfirmed).

### Configuration

- `_config/database.legacy.yml`: the `classname_value_remapping` key moved from `SilverStripe\ORM\DatabaseAdmin` to `SilverStripe\Dev\DbBuild`. If you override or extend this config on the old class, move it to the new one.

### Composer

- New requirement: `silverstripe/framework` `^6.3.10`.
- `silverstripe/recipe-cms` is now `^6.0` (was `^4.0 || ^5.0`). Silverstripe 4 and 5 are no longer supported.
- `sunnysideup/ecommerce` and `sunnysideup/dataobjectsorter` now require `dev-main` (was `5.x-dev`).
