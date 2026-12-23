# Fields supported in schemas/\*.yml

YAML with a twist: Flattened field names equivalent to nested. E.g. `foo.bar: value` and `foo:\n  bar: value`.

Note that we use the wording "schema" and "field set" alternatively to mean the same concept:
a group of related fields.

## Field set heading

Required field set attributes:

- name: Name of the field set, lowercased and with underscores to separate words.
  For programmatic use.
- title: Capitalized name of the field set, with spaces to separate words.
  For use in documentation section titles.
- description: Description of the field set. Two subsequent newlines create a new paragraph.
- fields: YAML array as described in the "List of fields" section below.

Optional field set attributes:

- short: Short version of the description to display in small spaces, such as the list of field sets.
  Short descriptions must not have newlines.
  Defaults to the main description when absent.
  If the main description has multiple paragraphs, then a 'short' description
  with no newlines is required.
- root (default false): Whether or not the fields of this field set should be namespaced under the field set name.
  Most field sets are expected to have their fields namespaced under the field set name.
  Only the "base" field set is expected to set this to true (to define a few root fields like `@timestamp`).
- group (default 2): To sort field sets against one another.
  For example the "base" field set has group=1 and is the first listed in the documentation.
  All others have group=2 and are therefore after "base" (sorted alphabetically).
- type (ignored): at this level, should always be `group`
- reusable (optional): Used to identify which field sets are expected to be reused in multiple places.
  See "Field set reuse" for details.
- short_override: Used to override the top-level fieldset's short description when nesting.
  See "Field set reuse" for details.
- alpha: Adds an alpha marker for the entire fieldset. The text provided in this attribute is used as content of the alpha marker in the documentation.
  Alpha notices should not have newlines. A field set cannot have both `alpha` and `beta`.
  See [Field stability](/reference/ecs-principles-design.md#_field_stability) for definitions.
- beta: Adds a beta marker for the entire fieldset. The text provided in this attribute is used as content of the beta marker in the documentation.
  Beta notices should not have newlines. A field set cannot have both `alpha` and `beta`.
  See [Field stability](/reference/ecs-principles-design.md#_field_stability) for definitions.

### Field set reuse

Unless otherwise noted via the `reusable` attribute, a field set is a group of
fields that will be defined at the root of the events.
As an example, the fields of the `event` field set are nested like: `{"event": {"id": "foo"}}`.

Field set reuse lets us define a group of fields that's expected to be used in
multiple places, like for example `geo`, which can appear under `source`, `destination` and other places:

```JSON
{
  "source": { "ip": "10.10.10.10", "geo": { "country_name": "..." } },
  "destination": { "ip": "10.42.42.42", "geo": { "country_name": "..." } }
}
```

The `reusable` attribute is composed of a few sub-attributes:

- top\_level (optional, default true): Is this field set expected at the root of
  events or is it only expected in the nested locations?
- expected (default []): list of places the field set's fields are expected.
  There are two valid notations to list expected locations.
- order (optional, default 2): Controls the order in which field sets are reused.
  Lower values are processed before higher values. Use this when a field set must
  already contain another reused field set before it is reused elsewhere.
- short_override (optional, default null): Sets the short description for the
  nested field, overriding the default top-level short description.
- normalize: Normalization steps that should be applied at ingestion time. Supported values:
  - array: the content of the field should be an array (even when there's only one value).

For example, `group` has `reusable.order: 1` and is reused in `user`. The `user`
field set uses the default order of 2 and is then reused in `destination`, so
`destination.user.group.id` is included. The same ordering works with custom
field sets. If a custom field set reuses `host` and needs the field sets already
nested in `host`, set `host`'s reuse order after those dependencies.
See [field reuse in the schema pipeline](../scripts/docs/schema-pipeline.md) for
more details on reuse and self-nesting.

The "flat" (or dotted) notation to represent where the fields are nested:

```YAML
  reusable:
    top_level: false
    expected:
      - network
      - network.inner
```

The above would nest field set `vlan` at `network.vlan.*` and `network.inner.vlan.*`:

```JSON
{
  "network": {
    "vlan": { },
    "inner": {
      "vlan": {}
    }
  }
}
```

In some cases we need to nest a field set within itself, as a different name,
which can be thought of loosely as a "role".
A good example is nesting `process` at `process.parent`, to capture the parent of a process.
In these cases, we replace the "flat" key name with a small object with keys `at` and `as`:

```YAML
  reusable:
    top_level: true
    expected:
      - { at: process, as: parent }
```

The above defines all process fields in both places:

```JSON
{
  "process": {
    "pid": 4242,
    "parent": {
      "pid": 1
    }
  }
}
```

The `alpha` or `beta` marker can optionally be used along with `at` and `as` to include a maturity marker in the field reuses section, marking specific reuse locations as alpha or beta.
These notices should not have newlines. A reuse entry cannot have both `alpha` and `beta`.

```YAML
  reusable:
    top_level: true
    expected:
    - at: user
      as: target
      alpha: Reusing these fields in this location is currently considered alpha.
    - at: user
      as: effective
      beta: Reusing these fields in this location is currently considered beta.
```

The `short_override` marker can optionally be used along with `at` and `as` to set the short description of the nested field, instead of defaulting to the top-level fieldset's short description.
Like short, descriptions must not have newlines.

```YAML
  reusable:
    top_level: true
    expected:
    - at: user
      as: target
      short_override: My special target short description.
```

### List of fields

Array of YAML objects:

```YAML
- name: version
  level: core
  type: keyword
```

Supported keys to describe fields

- name (required): Name of the field
- level (required, one of: core, extended): ECS Level of maturity of the field
- type (required): Type of the field. Must be set explicitly, no default.
- description (required): Description of the field
- required (optional): Fields expected in any ECS-compliant event. Currently, only `@timestamp` and `ecs.version`.
- short (optional): Short version of the description to display in small spaces.
  Short descriptions must not have newlines.
  Defaults to the main description when absent.
  If the main description has multiple paragraphs, then a 'short' description
  with no newlines is required.
- example (optional): A single value example of what can be expected in this field.
  Example values that are composite types (array, object) should be quoted to avoid YAML interpretation
  in ECS-generated artifacts and other downstream projects depending on the schema.
- multi\_fields (optional): Specify additional ways to index the field.
- index (optional): If `False`, means field is not indexed (overrides type). This parameter has no effect
  on a `wildcard` field.
- format: Field format that can be used in a Kibana index template.
- pattern (optional): A regular expression that expresses the expected constraints of the field's string values.
- expected_values (optional): An array of expected values for the field. Schema consumers can validate integrations and mapped data against the listed values. These values are the recommended convention, but users may also use other values.
- normalize: Normalization steps that should be applied at ingestion time. Supported values:
  - array: the content of the field should be an array (even when there's only one value).
- alpha (optional): Adds an alpha marker for the field. The text provided in this attribute is used as content of the alpha marker in the documentation. Note that when a whole field set is marked as alpha, it is not necessary nor recommended to mark all fields in the field set as alpha. Alpha notices should not have newlines. A field cannot have both `alpha` and `beta`.
- beta (optional): Adds a beta marker for the field. The text provided in this attribute is used as content of the beta marker in the documentation. Note that when a whole field set is marked as beta, it is not necessary nor recommended to mark all fields in the field set as beta. Beta notices should not have newlines. A field cannot have both `alpha` and `beta`.
- otel (optional): List of OTel Semantic Conventions mappings for this field. Each entry requires a `relation`
  key describing the relationship between this ECS field and an OTel attribute or metric. Additional properties
  are required or forbidden depending on the relation type. See the
  [OTel Mappings](../CONTRIBUTING.md#otel-mappings) section of CONTRIBUTING.md for the full relation type
  reference and validation rules.

  ```YAML
  otel:
    - relation: match
  ```

  ```YAML
  otel:
    - relation: equivalent
      attribute: exception.message
  ```

#### Guidance on `object` and `flattened` field types

An `object` type field with no defined children creates a namespace where any producer can define arbitrary subfields with any type. This bypasses ECS's type coordination guarantees — conflicts between producers cannot be detected or prevented by ECS.

A `flattened` type field indexes all leaf values as keywords regardless of their actual type. This avoids the mapping explosion that `object` causes when the key names are arbitrary (e.g., HTTP headers), but it sacrifices typed querying and aggregation.

Use of `object` with no defined children is acceptable only when the field represents **opaque, source-specific data** with a **homogeneous and well-defined shape** — for example, string keys with string values only (like `labels` and `container.labels`). Use of `flattened` is acceptable when the key names are arbitrary and unbounded, making `object` impractical due to mapping explosion (e.g., raw event payloads like `entity.raw`).

Neither type is appropriate when the subfields carry semantic meaning that consumers would need to query or aggregate on independently. In those cases, the subfields **must** be defined as explicit leaf fields in the schema with specified types and descriptions. Defining a container and deferring leaf definitions to individual integrations defeats the purpose of a common schema.

Supported keys to describe expected values for a field

```YAML
  allowed_values:
  - name: authentication
    description: ...
  - name: process
    description: ...
    expected_event_types:
      - start
      - iamgroot
```

- allowed\_values: list of dictionaries with the 'name' and 'description' of the expected values.
  Optionally, entries in this list can specify 'expected\_event\_types'. The `alpha` or `beta` field is also
  allowed here and will add a maturity marker to the allowed value in the ECS categorization docs.
- expected\_event\_types: list of expected "event.type" values to use in association
  with that category.

Supported keys when using the [alias field type](https://www.elastic.co/guide/en/elasticsearch/reference/current/alias.html)

```YAML
    - name: a_field
      level: extended
      type: alias
      path: another_field
      description: >
        An alias of another field.
```
- path (optional): The full path to the [aliases' target field](https://www.elastic.co/guide/en/elasticsearch/reference/current/alias.html#alias-targets).

#### Multi\_fields

- type (required): type of the multi\_fields
- name (optional): defaults to multi\_fields type

## Minimal example

```YAML
- name: my_fields
  title: My fields
  description: My awesome fields.
  fields:

    - name: a_field
      level: extended
      type: keyword
      example: 42
      description: >
        A description

        with multiple paragraphs

        requires you to provide a 'short' description as well.
      short: A short version of the description.

    - name: another_field
      level: extended
      type: keyword
      multi_fields:
      - type: text
        name: text
      example: I am Groot
      description: A short description that doesn't require an explicit 'short'.
```
