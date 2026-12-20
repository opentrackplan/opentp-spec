# Named types

Use a type when a concept has a name of its own. Two events can share one authentication method enum. Two lists that happen to contain the same strings can also have distinct identities.

## Shared enums

Save this file as `types/AuthMethod.yaml`.

```yaml
opentp: 2026-12
title: Authentication method
type: string
enum: [email, google, apple]
```

Write `method: {type: AuthMethod}` in the catalog. In an event, `method: {}` keeps the same domain and `method: {value: email}` chooses a constant. To share a narrower domain put this declaration in `types/SocialAuthMethod.yaml`.

```yaml
opentp: 2026-12
type: AuthMethod
enum: [google, apple]
```

A named refinement must point to its parent. An unrelated enum with the same members would define a different type. Titles are optional and have no effect on a generated type name.

## Objects and arrays

A file called `types/store/Product.yaml` defines `store/Product`. References always start at the types root.

```yaml
opentp: 2026-12
type: object
properties:
  product_id: {type: string, required: true}
  price: {type: number, minimum: 0, required: true}
  tags: {type: array, items: {type: string}}
```

A catalog can offer a basket with `items: {type: array, items: {type: store/Product}, minItems: 1}`. An event can require the basket and add a price ceiling. The inherited product ID remains required.

```yaml
items:
  required: true
  items:
    properties:
      price: {maximum: 500}
```

You can also name an array in its own file. Its immediate item must be a scalar or object. See [structured values](../semantics.md#structured-values) for presence, overlays and validation.

## Composite strings

One string can follow a shared naming convention. Save this definition as `types/Label.yaml`.

```yaml
opentp: 2026-12
type: string
template: "{verb} - {subject} - {detail}"
fragments:
  verb: {type: string, enum: [Open, Close]}
  subject: {type: string, enum: [Panel, Screen]}
  detail: {type: string}
```

`Open - Screen - Profile` is one string. In taxonomy it also exposes `verb`, `subject` and `detail` for search. In a payload it stays one value even inside a list. A fragment cannot itself refer to another composite.

## Discovery

The default directory is `/types` beneath the plan. To change it use `spec.paths.types.root`. The closest root owns each file. Omit only the final `.yaml` or `.yml` in a reference. Use `/` even on Windows. Do not mix document versions. Resolve missing references, duplicate names and cycles even in unused files.

Types supply structure, constraints and documentation. Set `required`, `name`, `policy`, `value` and `pii` on the field where they apply. Keep event-history `$ref` separate. [Named types](../semantics.md#named-types) defines the merge and identity rules.

## Migrating dictionaries

Keep the path relative to the old root. Replace the nested `dict.type` and `dict.values` with top-level `type` and `enum`. At each use replace the old primitive and `dict` pair with a single named `type`. This also applies to fragments, array elements and PII metadata. Retain descriptions and inline enums. Review incompatible use sites, exceptions and regenerated public client signatures before switching.
