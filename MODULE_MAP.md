# Module map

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
