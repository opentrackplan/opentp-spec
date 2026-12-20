# OpenTrackPlan Specification

OpenTrackPlan is an open standard for defining, validating and documenting analytics events.

> **OpenTrackPlan 2026-12** is supported by [opentp CLI](https://github.com/opentrackplan/opentp-cli) starting with 0.18.0. CLI 0.18.0 also reads 2026-11 and 2026-09. See the [migration notes](CHANGELOG.md#migration-from-2026-11) before converting a plan.

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

## Overview

Analytics implementations often break down in communication:

- Analysts describe events in Google Docs, Notion, or Confluence
- Developers implement events "as they understood"
- QA checks implementation "by eye"
- Data diverges from expectations

**OpenTrackPlan** provides a schema-first approach - events are described in YAML files with validation.

## Quick Start

Every document declares its own `opentp` format version. Keep it in the plan root, each event and each type. The separate `info.version` identifies your project.

Start with `opentp.yaml` in the project root.

```yaml
opentp: 2026-12

info:
  title: My Tracking Plan
  version: 1.0.0

spec:
  paths:
    events:
      root: /events
      template: "{area}/{event}.yaml"

  # Common fields: part of every event on every target
  targets:
    all:
      schema:
        event_name:
          type: string
          policy: fixed

  events:
    key:
      pattern: "^[a-z0-9_]+::[a-z0-9_]+$"
    taxonomy:
      area:
        title: Area
        type: string
        required: true
      event:
        title: Event
        type: string
        required: true
      action:
        title: Action
        type: string
        required: true
    payload:
      targets:
        all: [web, ios, android]
      # Field catalog: every field events may use
      schema:
        auth_method:
          type: string
          enum: [email, google, github]
        user_id:
          type: string
        dimension_1:
          type: string
```

Create an event in `events/auth/login.yaml`:

```yaml
opentp: 2026-12

event:
  key: auth::login

  taxonomy:
    action: User clicks the login button

  payload:
    schema:
      event_name:
        value: login
      auth_method:
        required: true
        example: email
      user_id:
        pii:
          kind: user_id
          masker: star
      dimension_1:
        name: orgType
        title: Organization Type
        example: enterprise
```

How this fits together:

- `spec.targets.all.schema` holds **common fields**: every event has them. `spec.targets.<targetId>.schema` holds the common fields of one target.
- `spec.events.payload.schema` is the **field catalog**: the fields events may use. An event lists the catalog fields it uses; a field that is neither in the catalog nor a common field is an error.
- Event fields inherit their type and constraints, so the event writes only what is specific to it: a fixed `value`, `required: true`, a narrower `enum`, or `{}` to list a field unchanged.
- If a taxonomy field is present in `spec.paths.events.template` (for example `{area}/{event}.yaml`), its value is extracted from the event file path and does not need to be duplicated in `event.taxonomy`.
- Use `name` when the payload key is a transport or vendor slot, but the field has a clearer logical/code-facing name: `dimension_1` keeps the canonical payload key while declaring `name: orgType`.
- Use `example` for a representative value used by documentation, mock data, and generators. It must satisfy the field.

### What every event must define (`policy`)

Some fields are **event characteristics** that every event must define, for example `event_name` or `application_id`. Set `policy` on the catalog or common field:

- `specified` - every event lists the field (`{}` is enough);
- `restricted` requires a later layer to provide a constant, an enum or a named finite refinement. Scalar arrays require a constant.
- `fixed` - every event sets its `value`.

A field with `policy: restricted` or `fixed`, and any field with a `value`, is present in every hit. `policy` replaces `valueRequired` (2026-01); the normative rules are in [Semantics](docs/semantics.md#policy).

## Documentation

- [Specification Overview](docs/index.md)
- [Semantics](docs/semantics.md) - normative rules: layers and merge, presence, policy, the event predicate, checks, extensions, ignore
- [Schema Reference](docs/schema/index.md)
  - [opentp.yaml](docs/schema/opentp-yaml.md)
  - [Event Files](docs/schema/events.md)
  - [Types](docs/schema/types.md)
- [Changelog and migration notes](CHANGELOG.md)

## JSON Schemas

Load the five files in the [local schema bundle](schemas) together for offline use. The versioned URLs below pin your editor to this format after publication.

| Schema | URL |
|--------|-----|
| Main config | `https://opentp.dev/schemas/2026-12/opentp.schema.json` |
| Events | `https://opentp.dev/schemas/2026-12/event.schema.json` |
| Types | `https://opentp.dev/schemas/2026-12/type.schema.json` |
| Field (shared) | `https://opentp.dev/schemas/2026-12/field.schema.json` |
| Version (shared) | `https://opentp.dev/schemas/2026-12/version.schema.json` |

Add to your YAML files:

```yaml
# yaml-language-server: $schema=https://opentp.dev/schemas/2026-12/opentp.schema.json
```

## Tools

- The [opentp CLI](https://github.com/opentrackplan/opentp-cli) validates plans and generates artifacts. With CLI 0.18.0, run `opentp migrate --to 2026-12 --dry-run --json` on a copy of a `2026-01` or `2026-09` plan. Review the file inventory, changes in required fields, warnings and blockers before applying. Plain `opentp migrate` retains the January to September route.

## Examples

- [Path-only taxonomy](examples/path-only) shows a complete event with just the version, key and payload. The path supplies all required taxonomy fields. Explicit `taxonomy: {}` also works.
- [Conformance cases](conformance/README.md) include expected diagnostics, effective fields and example hits.
- `examples/simple/` - minimal example: a catalog with two fields and one event that lists them
- `examples/orchard/` - shared authentication methods, a basket and an optional profile object
- `examples/labels/` - one composite string in taxonomy, payload and array items
- `examples/full/` - common fields with `policy`, slots, versions with aliases and `$ref`, map form, types, PII and a portable check
- `examples/extensions/` - vendor extensions (`x-acme-team`), tool-defined check ids, `spec.checks` and target common fields

## Repo checks

The checks require Bun 1.4.2 or later (`package.json` `packageManager`; older Bun versions cannot read `bun.lock`).

```bash
bun install --frozen-lockfile
bun scripts/validate.ts             # schemas, examples and docs YAML blocks
bun test scripts/validate.test.ts   # validator tests and independent Ajv checks
```

The test suite also checks the YAML fragments in context, including the two deliberately invalid examples. The CLI checks references and constraints across files.

## Specification Version

Version **2026-12** introduces named types, typed composite strings, objects and arrays of records. A type file can replace a November dictionary. The plan header stays mandatory and each event and type declares the same version. Short payloads and version histories remain available. See the [changelog](CHANGELOG.md).

## Contributing

Contributions are welcome! Please read our [Contributing Guide](CONTRIBUTING.md) before submitting a PR.

## License

Apache 2.0 - see [LICENSE](LICENSE) for details.

## Links

- Website: [opentp.dev](https://opentp.dev)
- GitHub: [github.com/opentrackplan](https://github.com/opentrackplan)
