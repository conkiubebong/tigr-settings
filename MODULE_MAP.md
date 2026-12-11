# Module map

## Capabilities

Install `tigr-settings` with `daomai install tigr-settings` and import `settings`. There are no external module dependencies. Release verification covers Windows x64 and Linux x64.

| Task | Public API | Source |
| --- | --- | --- |
| Parse a local settings file and report the first invalid or duplicate assignment | `parse_settings`, `Settings.error_line` | `settings.tg` |
| Read strings, booleans or bounded decimal integers with caller-selected defaults | `Settings.text`, `Settings.boolean`, `Settings.integer` | `settings.tg` |
| Merge defaults and overrides in deterministic precedence order | `merge_settings`, `parse_settings_layers` | `settings.tg` |
| Check required settings and validate typed scalar values | `validate_required`, `validate_text`, `validate_boolean`, `validate_integer` | `settings.tg` |

The caller supplies text in `KEY=VALUE` format. Booleans use lowercase `true` and `false`. The public API covers scalar settings and explicit layers.

See the [consumer example](README.md#install-and-example).

Generated from the current .tg source tree for **tigr-settings**.

- Distribution/import identifiers: `settings`

## Source ownership

- `settings.tg`

## Public API

- `settings.tg` — `boolean(self, key: str, fallback: bool)`
- `settings.tg` — `integer(self, key: str, fallback: int, minimum: int, maximum: int)`
- `settings.tg` — `merge_settings(base: Settings, overlay: Settings)`
- `settings.tg` — `parse_settings_layers(sources: list[str])`
- `settings.tg` — `parse_settings(source: str)`
- `settings.tg` — `required(self, key: str)`
- `settings.tg` — `text(self, key: str, fallback: str)`
- `settings.tg` — `validate_boolean(settings: Settings, key: str)`
- `settings.tg` — `validate_integer(settings: Settings, key: str, minimum: int, maximum: int)`
- `settings.tg` — `validate_required(settings: Settings, keys: list[str])`
- `settings.tg` — `validate_text(settings: Settings, key: str, allow_empty: bool = False)`

## Dependencies

- No import edges found.
