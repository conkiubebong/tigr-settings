# tigr-settings

Read local application settings with typed getters, defaults and inclusive integer bounds. This pure Tigr module covers scalar settings for consumers migrating from Python's Pydantic Settings.

## Capabilities

Install `tigr-settings` with `daomai install tigr-settings` and import `settings`. There are no external module dependencies. Release verification covers Windows x64 and Linux x64.

| Task | Public API | Source |
| --- | --- | --- |
| Parse a local settings file and report the first invalid or duplicate assignment | `parse_settings`, `Settings.error_line` | `settings.tg` |
| Read strings, booleans or bounded decimal integers with caller-selected defaults | `Settings.text`, `Settings.boolean`, `Settings.integer` | `settings.tg` |
| Merge defaults and overrides in deterministic precedence order | `merge_settings`, `parse_settings_layers` | `settings.tg` |
| Check required settings and validate typed scalar values | `validate_required`, `validate_text`, `validate_boolean`, `validate_integer` | `settings.tg` |

The caller supplies text in `KEY=VALUE` format. Booleans use lowercase `true` and `false`. The public API covers scalar settings and explicit layers.

## Install and example

```sh
daomai install tigr-settings
```

The distribution exposes `settings.tg` as `settings` and has no runtime module dependencies. Save this example as `app.tg` and run `daomai run app.tg`.

```tigr
from settings import Settings, parse_settings

config: Settings = parse_settings("report.rows=50\nreport.enabled=true\n")
print(config.integer("report.rows", 100, 1, 1000))
print(config.boolean("report.enabled", False))
```

- Each assignment is `KEY=VALUE`. The parser trims whitespace, keeps empty values and allows blank lines and whole-line `#` comments. Keys may contain ASCII letters, digits, underscore, dot and hyphen.
- `error_line` reports the first invalid or duplicate assignment with a 1-based line number. Getters use the caller's fallback if the file has a parse error, a key is absent or a value is invalid.
- `boolean` accepts `true` and `false`. `integer` accepts signed base-10 values, rejects overflow and checks the caller's bounds. `text` preserves internal characters including `=`.

The caller reads the settings file or constructs the text. This version provides scalar getters, required-key validation through `Settings.required` and `validate_required`, typed scalar validators (`validate_text`, `validate_boolean`, and `validate_integer`), and deterministic low-to-high precedence layers through `parse_settings_layers`. Schema generation and full Pydantic compatibility remain outside its API.

```sh
daomai run --strict --path . tests/settings_probe.tg
daomai build tests/settings_probe.tg --path . --release -o settings-test
./settings-test
```

On Windows use `settings-test.exe` as the build output. Tested on Windows and Linux x64 using DaoMai 0.2.1. Relevant references include [Pydantic Settings](https://docs.pydantic.dev/latest/concepts/pydantic_settings/) and [config-rs](https://github.com/rust-cli/config-rs). Licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE).
## API reference

Import the class and free functions with `from settings import <name>`. Call methods on a `Settings` instance.

| API | Behavior |
| --- | --- |
| `Settings()` | Create an empty settings object. `values` maps keys to strings and `error_line` is zero on success. |
| `Settings.text(key, fallback)` | Read a string, including an explicitly empty value. Use the fallback for an absent key or parse error. |
| `Settings.required(key)` | Return true for a present, nonempty value after successful parsing. |
| `Settings.boolean(key, fallback)` | Read lowercase `true` or `false`. Use the fallback for all other cases. |
| `Settings.integer(key, fallback, minimum, maximum)` | Read a signed decimal integer in the inclusive bounds or return the fallback. A leading minus is accepted and a leading plus is rejected. |
| `parse_settings(source)` | Parse assignment text, reporting the first invalid or duplicate assignment as a one-based line number. |
| `merge_settings(base, overlay)` | Return a new object with overlay values overriding base values. Report the base error first if both inputs failed. |
| `parse_settings_layers(sources)` | Parse source strings from low to high precedence. On failure, report the line number within the failing layer. |
| `validate_required(settings, keys)` | Return `0` if all keys have nonempty values, a one-based position in `keys` for the first missing or empty key, or `-1` on parse error. |
| `validate_text(settings, key, allow_empty=False)` | Check that a string value exists, optionally accepting an empty value. |
| `validate_boolean(settings, key)` | Check that a value exists and is exactly `true` or `false`. |
| `validate_integer(settings, key, minimum, maximum)` | Check signed decimal syntax and inclusive bounds. Use a minimum above the smallest signed 64-bit integer because this helper computes `minimum - 1` as a sentinel. |


## Module map

See [MODULE_MAP.md](MODULE_MAP.md) for source ownership, public API signatures and import/dependency edges.

