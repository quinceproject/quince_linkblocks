# Changelog

All notable changes to this module are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the versioning follows
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.6] - 2026-12-14

### Added

- **Latvian and Estonian translations.** The module now ships in Polish and eleven more
  languages.

### Fixed

- **Admin menu tab names follow the shop languages.** The tab now has a translatable
  name, and the upgrade re-translates tab names in every installed language.
- **Screen titles are translated.** The title passed to the panel was plain English text.
- **Multilingual fields open on the employee's language.**

## [0.1.5] - 2026-12-10

### Added

- **Translations in nine languages**: French, Spanish, Italian, German, Czech, Portuguese
  (Portugal), Ukrainian, Lithuanian and Slovak, in `translations/<locale>/`.

## [0.1.4] - 2026-11-16

### Changed

- New module logo: the letter Q in the project gradient.
- Files in `src/` stop when opened directly instead of through PrestaShop.

## [0.1.3] - 2026-11-15

### Security

- Links accept only `http`, `https`, `mailto`, `tel` and addresses within the shop.
  A `javascript:` address is not saved and is not shown, also for links saved before
  this version.

## [0.1.2] - 2026-11-15

### Security

- Every back-office screen of the module checks the employee's permissions. Before,
  any logged-in employee, whatever their profile, could change the footer links. The
  screens now belong to the module's own menu tab (`AdminQuinceLinkblocks`): grant it to
  a profile under **Advanced Parameters → Team → Permissions**. SuperAdmin needs nothing.
  A profile that had access through the hidden `AdminQuince` tab needs access to this
  tab now.

## [0.1.1] - 2026-11-10

### Changed

- Polish translation completed: the texts added since the previous translation are now translated.

## [0.1.0] - 2026-11-10

First public release.

### Added

- Blocks of links for the footer, each with a heading per language, an option to
  hide the heading, a switch to show or hide the block, and a hook that places it in
  a footer column.
- Links to a category, a content page or an address of your own, with an optional
  caption per language and an option to open in a new tab. Category and content page
  links take their name and address from the catalogue when the page is shown.
- Blocks and links reordered by dragging.
- Polish translation.
