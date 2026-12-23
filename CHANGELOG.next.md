<!-- When adding an entry to the Changelog:

- Please follow the Keep a Changelog: http://keepachangelog.com/ guidelines.
- Please insert your changelog line ordered by PR ID.
- Make sure you add your entry to the correct section (schema or tooling).

Thanks, you're awesome :-) -->

## Unreleased

### Schema Changes

#### Breaking changes

#### Bugfixes

- `gen_ai.response.finish_reasons` is now a `keyword` array (`normalize: [array]`) instead of a `nested` field, matching its description, example, and the OpenTelemetry definition. [#2553](https://github.com/elastic/ecs/issues/2553)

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
