# String, JSON and vector CASTs for refresh writes

This part of the [refresh plan](https://github.com/windtalker/tidb/blob/docs/tiflash-strict-mode/docs/design/2026-12-16-tiflash-strict-mode/implementation.md)
covers string targets and vector dimensions. The reference is TiDB's
[vectorized CAST implementation](https://github.com/pingcap/tidb/blob/771b32305b29ccc04b47c0bc85395a396c3d604f/pkg/expression/builtin_cast_vec.go)
and its scalar equivalents.

## String width and padding

TiFlash applies the output `FieldType` to the converted value. A width of
one keeps the first character of `你好` for a UTF-8 target. A binary target
counts bytes. Excess data normally raises an error on a strict write.
With `TRUNCATE_AS_WARNING`, the conversion keeps the prefix and records a warning.

For nonbinary targets, the field type matters when only trailing whitespace
exceeds the width. `TypeString` discards it silently and `TypeVarchar` records
a warning. TiDB encodes an explicit `CAST AS CHAR` as `TypeVarString`, which
uses the ordinary truncation policy even for trailing whitespace.

Fixed-width binary targets pad short values with zero bytes. If padding
would exceed the request's `max_allowed_packet`, strict writes fail and loose
writes return NULL with a warning. Check the serialized field type when
validating refresh plans. A non-nullable target cannot represent this NULL
and can leave an empty string in its place.

## JSON and vector conversions

JSON and vector conversions skip SQL NULL rows and apply the target width
to the serialized text. JSON output uses the target character set. A vector's
text representation contains only ASCII. For example, under the warning policy,
`[1,2]` becomes `[` at width one and stays `[1,2]` at width five.
The analyzer includes the output field type in the expression name so these
two results can coexist in one projection.

For a vector target, `flen` specifies the required dimension. A mismatch
raises an error even with `TRUNCATE_AS_WARNING`. The function reports that it
can throw so short-circuited expressions can skip unselected rows.

## Verification

`StrictCast.StringLengthAndBinaryPadding` checks widths and the packet limit.
`StrictCast.VectorOutputMetadata` builds two CASTs over the same input with
different output widths. The JSON and vector tests cover strict errors, loose
warnings, NULL rows and vector dimension checks.

```sh
cmake-build-debug/dbms/gtests_dbms --gtest_filter='StrictCast.StringLengthAndBinaryPadding:StrictCast.VectorOutputMetadata:TestTidbConversion.*AsString*:TestCastJsonAsString.*:Vector.*'
```
