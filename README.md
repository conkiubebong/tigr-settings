# tigr-settings

Parse and validate typed application configuration from `KEY=VALUE` files, layered sources and environment variable overlays. Platform-independent pure Tigr.

## Install

```
daomai install tigr-settings
```

## Quick start

```tigr
import settings

src = "server.host=localhost\nserver.port=8080\ndebug=false\n"
cfg = settings.parse_settings(src)

host = cfg.text("server.host", "127.0.0.1")
port = cfg.integer("server.port", 80, 1, 65535)
debug = cfg.boolean("debug", False)

# Access nested section
db = cfg.section("server")
print(db.text("host", ""))   # "localhost"
```

## API

### `parse_settings(source: str) -> Settings`
Parse `KEY=VALUE` assignments, blank lines and `#` comments. Supports `KEY[]=VALUE` for list entries and dot-separated keys like `server.port`.

### `parse_settings_layers(sources: list[str]) -> Settings`
Parse multiple sources from low to high precedence and merge them.

### `parse_settings_env(prefix: str, env: dict[str, str]) -> Settings`
Build a `Settings` from environment variables with a given prefix. `APP_DATABASE_HOST` with prefix `APP` maps to `database.host`.

### `merge_settings(base: Settings, overlay: Settings) -> Settings`
Overlay keys replace base keys; overlay list keys replace base list keys of the same name.

### `Settings`
Parsed settings. Fields: `values`, `list_keys`, `list_items`, `error_line`.

### `Settings.text(key: str, fallback: str) -> str`
Return the configured string or the fallback.

### `Settings.boolean(key: str, fallback: bool) -> bool`
Read `true`/`false`, return the fallback for other values.

### `Settings.integer(key: str, fallback: int, minimum: int, maximum: int) -> int`
Read a signed decimal integer within inclusive bounds.

### `Settings.required(key: str) -> bool`
True when a parsed key exists and has a non-empty value.

### `Settings.section(prefix: str) -> Settings`
Return a new `Settings` with only keys under `prefix`, with the prefix stripped.

### `Settings.get_list(key: str) -> list[str]`
Return all values for a `KEY[]` array key.

### `validate_required(settings: Settings, keys: list[str]) -> int`
Return the 1-based position of the first missing key, or 0 when all are present.

### `validate_integer(settings: Settings, key: str, minimum: int, maximum: int) -> bool`
Validate a signed decimal integer against inclusive bounds.

### `validate_boolean(settings: Settings, key: str) -> bool`
Validate that a key contains exactly `true` or `false`.

### `SettingsSchema`
Declarative schema. Build with `.require()` and `.optional()`, then call `.validate(settings)` to get a list of error strings.

## Platform support

| Platform | Status |
|----------|--------|
| Windows x64 | ✅ |
| Linux x64 | ✅ |
| Android ARM64 | ✅ |

## License
MIT or Apache-2.0 — see LICENSE files.
