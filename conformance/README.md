# OpenTrackPlan conformance cases

[`cases.json`](cases.json) is a set of independent, synthetic plan trees for
OpenTrackPlan 2026-12. Expected results describe the [specification](../docs/semantics.md).
Keep them independent of the output of any one reader. A tool can use the corpus
offline without a package manager or a running server.

## Running a case

1. Start with an empty directory for each `id`. Materialize the relative paths in
   `files` as UTF-8. An object represents a complete document and can be written
   as JSON, a subset of YAML. A string is the exact document text. Write it
   verbatim, including numeric tokens. Never combine cases or follow external paths.
2. Check each document against the corresponding Draft 7 schema under
   [`schemas/`](../schemas/). The unordered `structural` list names exactly the
   files that should fail this check, independently of event discovery.
3. Load the plan using its declared roots, template and version. Inspect
   `result`. `valid` means the plan is valid, possibly with warnings. `structure`
   means rejection by schema. Other labels identify the expected family of
   semantic errors. Additional diagnostics may coexist. Diagnostic text and
   ordering are implementation details.
4. Where present, `sources` identify relevant nodes in the original documents.
   A `file` is relative to the case root and `segments` is an ordered list of
   keys or indexes. Keep literal dots and colons in names.
5. For valid inputs compare the supplied projections in `expect`. These are
   partial observations, so omitted properties are unconstrained.

## Observations

- `taxonomy` checks typed, flattened metadata. `targets`, `current`, `versions`
  and `values` check resolved payloads. `omittedExample` checks that an inherited
  example disappeared from the effective field. Keep the original file intact.
- `skipped` lists excluded paths. `overlap` records the expected evidence of
  two event predicates accepting a common hit.
- `hits` gives a target and input payload. `recognized` and `valid` contain
  pairs of event key and version name, or `null` for an unversioned payload.
  Compare sets. Recognition uses the membership predicate. A recognized hit can
  still violate a required field, type or other constraint.
- `exactInteger` is the mathematical value as a decimal string. Keep it exact
  through export or stop with an explicit precision diagnostic. Rounding to a
  nearby integer is a failure.

## Maintaining the suite

Run `bun install --frozen-lockfile`, `bun scripts/validate.ts` and
`bun test scripts/validate.test.ts` with Bun 1.4.2 or newer. These check
source paths and per-document structural expectations with both the subset
validator and Ajv Draft 7. The Rust reader exercises semantic
expectations and projections with `cargo test --locked --test spec_2026_11`
in the sibling CLI checkout. Copy the file unchanged into the CLI test data
when updating the suite. Add a positive control for a rejection rule and keep
optional tool settings, live webhooks and private plans out of the data.

## Example traffic

Use [orchard.json](orchard.json) with [Orchard](../examples/orchard) and
[labels.json](labels.json) with [Labels](../examples/labels) on the web target.
Each entry supplies a payload and an independent `outcome`. A recognized
invalid payload has structured `segments` and a constraint `code`. The optional
`fragment` identifies a capture of the string at that location. `extra` counts
unexpected properties at their first undeclared ancestor.
