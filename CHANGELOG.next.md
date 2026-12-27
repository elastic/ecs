<!-- When adding an entry to the Changelog:

- Please follow the Keep a Changelog: http://keepachangelog.com/ guidelines.
- Please insert your changelog line ordered by PR ID.
- Make sure you add your entry to the correct section (schema or tooling).

Thanks, you're awesome :-) -->

## Unreleased

### Schema Changes

#### Breaking changes

#### Bugfixes

- Change `gen_ai.request.encoding_formats`, `gen_ai.request.stop_sequences`, and `gen_ai.response.finish_reasons` from `nested` to `keyword` arrays, matching the OpenTelemetry `string[]` attributes. [#2553](https://github.com/elastic/ecs/issues/2553)

#### Added

#### Improvements

#### Deprecated

### Tooling and Artifact Changes

#### Breaking changes

#### Bugfixes

- Preserve the Elasticsearch default for unspecified `doc_values` on non-indexed fields. [#2492](https://github.com/elastic/ecs/issues/2492)

#### Added

#### Improvements

#### Deprecated
