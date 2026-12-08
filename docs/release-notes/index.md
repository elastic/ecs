---
navigation_title: Elastic Common Schema (ECS)
mapped_pages:
  - https://www.elastic.co/guide/en/ecs/current/releasenotes.html
applies_to:
  stack: all
  serverless: all
---

# Elastic Common Schema (ECS) release notes

Review the changes, fixes, and more in each version of ECS.

To check for security updates, go to [Security announcements for the Elastic stack](https://discuss.elastic.co/c/announcements/security-announcements/31).

% Release notes include only features, enhancements, and fixes. Add breaking changes, deprecations, and known issues to the applicable release notes sections.

% ## version.next [ecs-next-release-notes]

% ### Features and enhancements [ecs-next-features-enhancements]
% *

% ### Fixes [ecs-next-fixes]
% *

## 9.6.0 [ecs-9-6-0-release-notes]

### Features and enhancements [ecs-9-6-0-features-enhancements]

* Add `namespace` field to `service` schema. [#2688](https://github.com/elastic/ecs/pull/2688)
* Add `conversation.id` field to `gen_ai` schema. [#2697](https://github.com/elastic/ecs/pull/2697)
* Add `tool.source.name`, `tool.source.type`, `tool.source.address`, `usage.cache_read.input_tokens` and `usage.cache_write.input_tokens` fields to `gen_ai` schema from RFC 0060. [#2711](https://github.com/elastic/ecs/pull/2711)
* Update OTel semantic conventions to 1.44.0, support the `definition/2` model format and load GenAI conventions from `semantic-conventions-genai`. [#2709](https://github.com/elastic/ecs/pull/2709)
* Detect type conflicts when adding intermediate fields. [#2671](https://github.com/elastic/ecs/pull/2671)

### Fixes [ecs-9-6-0-fixes]

* Clarify that `x509.serial_number` must be uppercase base 16 without colons. [#2722](https://github.com/elastic/ecs/pull/2722)


## 9.5.0 [ecs-9-5-0-release-notes]

### Features and enhancements [ecs-9-5-0-features-enhancements]

* Add `vulnerability.status` field with allowed values `open`, `fixed`, `reopened`, `unknown`. [#2662](https://github.com/elastic/ecs/pull/2662)
* Add `host.tags` field. [#2674](https://github.com/elastic/ecs/pull/2674)
* Streamline RFC process from four stages (Strawperson, Draft, Candidate, Finished) to a single Proposal stage with target maturity. [#2600](https://github.com/elastic/ecs/pull/2600)

### Fixes [ecs-9-5-0-fixes]

* Fix GenAI integer fields to use `long` datatype per ECS conventions. [#2646](https://github.com/elastic/ecs/pull/2646)


## 9.4.0 [ecs-9-4-0-release-notes]

### Features and enhancements [ecs-9-4-0-features-enhancements]

* Add `alpha` field maturity attribute, mirroring `beta` with mutual exclusion. [#2599](https://github.com/elastic/ecs/pull/2599)
* Document field stability definitions (alpha, beta, GA) in design principles. [#2599](https://github.com/elastic/ecs/pull/2599)
* Increase composable template `total_fields.limit` from 2000 to 2500. [#2584](https://github.com/elastic/ecs/pull/2584)
* Remove the `experimental/` build pipeline and unused `cgroup.*` fields; alpha and beta fields now live in `schemas/`. [#2599](https://github.com/elastic/ecs/pull/2599)
* Add `entity.attributes.*`, `entity.lifecycle.last_activity`, and `entity.relationships.*` fields from RFC 0054. Introduce reusable `entity_reference` field set for shared relationship identifier keys. [#2648](https://github.com/elastic/ecs/pull/2648)

## 9.3.0 [ecs-9-3-0-release-notes]

### Features and enhancements [ecs-9-3-0-features-enhancements]

* Added details for implementation of url.query to avoid ambiguity [#2488](https://github.com/elastic/ecs/pull/2488)
* Added `cloud` and `orchestrator` as allowed values for `entity.type`. [#2567](https://github.com/elastic/ecs/pull/2567)
* Allow entity fields at root level. [#2567](https://github.com/elastic/ecs/pull/2567)
* Added `entity.target` for self-nesting. [#2567](https://github.com/elastic/ecs/pull/2567)
* Added the target field to be nested under host [#2571](https://github.com/elastic/ecs/pull/2571)

## 9.2.0 [ecs-9-2-0-release-notes]

### Features and enhancements [ecs-9-2-0-features-enhancements]

* Add `device` value to `event.type` [#2524](https://github.com/elastic/ecs/pull/2524)
* Add new `device` fields [#2530](https://github.com/elastic/ecs/pull/2530)
* Added `entity` fieldset as beta [#2537](https://github.com/elastic/ecs/pull/2537)


## 9.1.0 [ecs-9-1-0-release-notes]

### Features and enhancements [ecs-9-1-0-features-enhancements]

* Add `gen_ai` fields to schema as beta. [#2475](https://github.com/elastic/ecs/pull/2475)
* Allow Unicode characters in generated ECS yml files. [#2478](https://github.com/elastic/ecs/pull/2478)
* Update semconv version used in file generation to v1.34.0 [#2483](https://github.com/elastic/ecs/pull/2483)

### Fixes [ecs-9-1-0-fixes]

* Add `origin_referrer_url` and `origin_url` fields, which indicate the origin information to the file, process and dll schemas [#2441](https://github.com/elastic/ecs/pull/2441)
* Add `thumbprint_sha256` to `code_signature` schema. [#2452](https://github.com/elastic/ecs/pull/2452)
* Fix otel urls for fieldsets with underscores. [#2486](https://github.com/elastic/ecs/pull/2486)


## 9.0.0 [ecs-9-0-0-release-notes]

### Features and enhancements [ecs-9-0-0-features-enhancements]

* Define base encoding of `x509.serial_number`. [#2383](https://github.com/elastic/ecs/pull/2383)
* Restrict the encoding of `x509.serial_number` to base 16. [#2398](https://github.com/elastic/ecs/pull/2398)
* Promote beta fields to GA. [#2411](https://github.com/elastic/ecs/pull/2411)
* Add mapping between ECS and OpenTelemetry. [#2415](https://github.com/elastic/ecs/pull/2415)
* Set synthetic_source_keep = none on fields that represent sets. [#2422](https://github.com/elastic/ecs/pull/2422)
* Increase ignore_above value for url.query. [#2424](https://github.com/elastic/ecs/pull/2424)
* Add `origin_referrer_url` and `origin_url` fields, which indicate the origin information to the file, process and dll schemas. [#2441](https://github.com/elastic/ecs/pull/2441)

### Fixes [ecs-9-0-0-fixes]

* Fix link rendering issues and usage of http in links. [#2423](https://github.com/elastic/ecs/pull/2423)
* Fix link rendering for additional fields. [#2458](https://github.com/elastic/ecs/pull/2458)
