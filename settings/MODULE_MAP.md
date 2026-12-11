# Module map

## Capabilities

Install `tigr-settings` with `daomai install tigr-settings` and import `settings`. There are no external module dependencies. Release verification covers Windows x64 and Linux x64.

| Task | Public API | Source |
| --- | --- | --- |
| Parse a local settings file and report the first invalid or duplicate assignment | `parse_settings`, `Settings.error_line` | `settings.tg` |
| Read strings, booleans or bounded decimal integers with caller-selected defaults | `Settings.text`, `Settings.boolean`, `Settings.integer` | `settings.tg` |
| Access nested dot-separated keys and extract a named section | `Settings.text("a.b")`, `Settings.section("a")` | `settings.tg` |
| Read list values declared with KEY[]=VALUE syntax | `Settings.get_list` | `settings.tg` |
| Merge defaults and overrides in deterministic precedence order | `merge_settings`, `parse_settings_layers` | `settings.tg` |
| Overlay environment variables with a prefix onto settings | `parse_settings_env` | `settings.tg` |
| Check required settings and validate typed scalar values | `validate_required`, `validate_text`, `validate_boolean`, `validate_integer` | `settings.tg` |
| Declare a typed schema and validate a Settings object against it | `SettingsSchema`, `SettingsSchemaField` | `settings.tg` |

The caller supplies text in `KEY=VALUE` or `KEY[]=VALUE` format. Booleans use lowercase `true` and `false`. Dot-separated keys (`database.host`) are stored verbatim; `section("database")` extracts a subset. Environment variables with a given prefix are mapped via `parse_settings_env`. `SettingsSchema` enforces required keys, integer bounds and boolean format.

See the [consumer example](README.md#install-and-example).

Generated from the current .tg source tree for **tigr-settings**.

- Distribution/import identifiers: `settings`

## Source ownership

- `settings.tg`

## Public API

- `settings.tg` — `boolean(self, key: str, fallback: bool)`
- `settings.tg` — `get_list(self, key: str)`
- `settings.tg` — `integer(self, key: str, fallback: int, minimum: int, maximum: int)`
- `settings.tg` — `merge_settings(base: Settings, overlay: Settings)`
- `settings.tg` — `parse_settings_env(prefix: str, env: dict[str, str])`
- `settings.tg` — `parse_settings_layers(sources: list[str])`
- `settings.tg` — `parse_settings(source: str)`
- `settings.tg` — `required(self, key: str)`
- `settings.tg` — `section(self, prefix: str)`
- `settings.tg` — `SettingsSchema.optional(self, key: str, field_type: str, default: str, min_value: int, max_value: int)`
- `settings.tg` — `SettingsSchema.require(self, key: str, field_type: str, min_value: int, max_value: int)`
- `settings.tg` — `SettingsSchema.validate(self, settings: Settings)`
- `settings.tg` — `text(self, key: str, fallback: str)`
- `settings.tg` — `validate_boolean(settings: Settings, key: str)`
- `settings.tg` — `validate_integer(settings: Settings, key: str, minimum: int, maximum: int)`
- `settings.tg` — `validate_required(settings: Settings, keys: list[str])`
- `settings.tg` — `validate_text(settings: Settings, key: str, allow_empty: bool = False)`

## Dependencies

- No import edges found.
