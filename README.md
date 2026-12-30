# wang-json-schema

English | [简体中文](README-CN.md)

A bounded, explicitly supported JSON Schema subset and RFC 6901 JSON Pointer,
over exact checked WangJson 773cb30a (canonical dependency; old tag untouched).
This library is not a full dialect or a security authorization layer.

```toml
[dependencies]
JsonSchemaCodec = { git = "https://github.com/neko233-com/wang-json-schema", branch = "main" }
```
Retain the reviewed exact lock.

- Validate(schemaText,dataText) -> Validation { Ok, Error }. Prevalidate the
  entire schema (even absent property schemas) before evaluating data.
- Supported keywords: type (integer, number, boolean, string, object, array,
  null), required (unique string names), properties (object of schemas),
  items (single object schema), minimum/maximum (int64), minLength/maxLength
  (Unicode scalar count), enum (nonempty ≤256 structurally unique values).
  Data numbers use WangJson's exact signed64 integer subset. Object order
  irrelevant to enum equality, array order significant.
- Object schemas only; unsupported keywords including $ref, boolean schemas,
  combinators and unknown type strings fail closed. Extra object properties
  remain allowed, type-specific constraints ignore unrelated data kinds
  as in the specified subset. No remote resolution or network.
- ResolvePointer(jsonText,pointer) -> PointerResult { Ok, Type, Text, Error }.
  Stock checked pointer uses ~0/~1, canonical array indices, empty keys,
  exact null vs missing distinction. Type "int" for integers and "bool"
  for booleans. Errors report '$/escaped~1key' and '[index]' paths.
- Schema input ≤64KiB, depth32/tokens8192/keys1024; data ≤1MiB,
  depth64/tokens65536/keys4096; schema/value validation shares 65536
  visit/compare budget; pointer ≤2048 scalars and 64 segments. Refusals
  always Ok=false, no partial evaluation claim.

Mac CWANG=0 compiler1975465: root check ownership clean and four focused
tests covering strict invalid schema, Unicode lengths, structural enum,
pointer errors and null. No new native/cross-platform/full-schema claim.

```sh
CWANG=0 wang check .
CWANG=0 wang test tests/JsonSchema.test.wang --strict -j 1
```
