# moodle-plugin-samples

Sample Moodle plugin structure examples and notes for learning Moodle plugin development.
## What this repository contains

Learning notes and small examples about how a Moodle plugin is structured.

## Typical Moodle plugin structure

- `version.php` - plugin version and maturity information
- `lib.php` - main plugin library functions
- `lang/en/` - English language strings
- `db/install.xml` - database schema definition
- `db/access.php` - capability definitions
- `classes/` - plugin classes (PSR-style autoloading)
- `templates/` - Mustache templates for output

## Notes

- Every Moodle plugin needs a unique frankenstyle component name, for example `local_example` or `mod_example`.
- Language strings live in `lang/en/<component>.php` and are loaded with `get_string()`.
- Capabilities defined in `db/access.php` control what users can do.
- After adding or changing files, visit Site administration > Notifications to run the upgrade.

## Purpose

This is a personal learning repository for understanding Moodle plugin development step by step.
