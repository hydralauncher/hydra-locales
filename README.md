# hydra-locales

Translations shared across Hydra projects. Every folder that holds an `en.json` is one set of strings, and each file in it is one language.

| Folder | Used by | What it holds |
| --- | --- | --- |
| `common/push/` | hydra-api | Text for push notifications on Android and iOS |
| `installer/` | hydra-installer | The Windows installer and uninstaller |
| `launcher/` | Hydra Neo (desktop) and Hydra in the browser | The launcher's interface |

`common/` holds strings that more than one project shows to users. Strings that belong to a single app (Big Picture, mobile) will get their own folders as they move here.

## Format

Files are [i18next](https://www.i18next.com/) JSON, named after the language code: `en.json`, `pt-BR.json`, `zh.json`. A file is either flat (`{"key": "text"}`, like `common/push/`) or grouped one level deep into namespaces (`{"settings": {"key": "text"}}`, like `launcher/`). Namespaced keys are written `settings.key` in validation errors.

- `en.json` is the source. A key has to exist there before any other language can use it.
- Placeholders look like `{{displayName}}`. Keep every placeholder from the English text, spelled exactly the same.
- Plurals use i18next suffixes: `key_one`, `key_other`, and `key_zero`, `key_two`, `key_few` or `key_many` where the language has them. Write exactly the forms `new Intl.PluralRules(code).resolvedOptions().pluralCategories` returns for the language, no more and no fewer. `key_zero` is also allowed in every language: i18next uses it for a count of 0. Plural forms may leave out `{{count}}`, and may show it where English doesn't (Russian's `one` form also covers 21 and 31).

## Languages

`languages.json` lists every supported language. Each folder needs a file for every one of them, and each file needs every key in `en.json`. A file for a language that is not listed fails validation.

A pull request that adds or renames a key in `en.json` has to translate it into every listed language in the same pull request. CI rejects it otherwise, so nothing reaches users in English by accident. To add a language, list it in `languages.json` and add its complete file in every folder.

`launcher/` is the exception: a language may leave keys out, and the launcher shows the English text for them. The launcher adds strings with every release, before translators get to them. Its files still need to exist for every language, and every key they do have must exist in `en.json` with the same placeholders.

## Translating

1. Edit or create `<folder>/<language>.json`, for example `common/push/de.json` or `launcher/de.json`.
2. Run `node scripts/validate.mjs`. It checks JSON syntax, formatting, placeholders, plural forms, language codes, and that every listed language has every key (outside `launcher/`). `node scripts/validate.mjs --fix` repairs formatting.
3. Open a pull request.

## Using it in a project

Pin a release tag as a git dependency:

```json
"@hydralauncher/locales": "github:hydralauncher/hydra-locales#v0.1.0"
```

Files are then available at `@hydralauncher/locales/common/push/<language>.json`, `@hydralauncher/locales/installer/<language>.json` or `@hydralauncher/locales/launcher/<language>.json`, and the list of languages at `@hydralauncher/locales/languages.json`. Projects without npm can add this repository as a git submodule pinned to the same tag.

Hydra Neo does that: this repository is its `assets/locales` submodule, and both the desktop app and the web app read `launcher/` from there. A change to `launcher/en.json` lands here first; the Neo pull request that uses it then moves the submodule to that commit.

hydra-installer does the same with `installer/`: it embeds every file in that folder when it builds, so a language added here reaches the installer once its submodule moves, with no change to its code.

## Releasing

Bump `version` in `package.json`, merge, then push a matching tag (`v0.2.0`). The release workflow validates the files and publishes the GitHub release.
