# Temporal CASTs and DATE() for refresh writes

The [refresh plan](https://github.com/windtalker/tidb/blob/docs/tiflash-strict-mode/docs/design/2026-12-16-tiflash-strict-mode/implementation.md)
covers temporal CASTs and the `DATE()` check after an implicit CAST.
See TiDB's [datetime parser](https://github.com/pingcap/tidb/blob/771b32305b29ccc04b47c0bc85395a396c3d604f/pkg/types/time.go)
and [vectorized CASTs](https://github.com/pingcap/tidb/blob/771b32305b29ccc04b47c0bc85395a396c3d604f/pkg/expression/builtin_cast_vec.go).

## Parsing, rounding and warnings

When rounding a fraction carries into the next second or an explicit time zone
requires conversion, `MyTime` checks the original calendar date first.
Even with `ALLOW_INVALID_DATES`, `2024-02-30 00:00:00+01:00` must fail on a
strict write. With `TRUNCATE_AS_WARNING` it produces NULL and one warning
with code 1292. Without the offset or a carry, `ALLOW_INVALID_DATES` can
preserve February 30. The loose result requires a nullable output field.
A non-nullable field can leave a zero time in its place.

Rounding precedes offset conversion. At precision zero in UTC,
`9999-12-31 23:59:59.9+08:00` becomes `9999-12-31 16:00:00` even though
the carry temporarily reaches year 10000. The carry follows Go's calendar
across day, month and year boundaries, including the leap day of year zero.
For example, `0000-01-01 23:59:59.999999` rounds to `0000-01-02 00:00:00`.

TiDB's parser can keep the parsed fields and append a warning even on a
strict write. At precision three, `2024-01-02 03:04:05.123junk` retains
`2024-01-02 03:04:05.123` with one warning 1292. The compact form
`20240102030405.123junk` produces two warnings. At precision zero,
`20240102.0304056` retains `03:04:05` with one warning. Any invalid calendar
date still goes through the statement's error policy after parsing.

TiDB keeps the scanned hour in `24010203x` and warns once. In `24010203x.12`
the second scan supplies the seconds and clears the first scan error.
A missing digit in `240102x` fails even on a loose write. String-to-time
CASTs can therefore throw, and masked evaluation must skip unused rows.

For two malformed inputs with separators, `2024-01-02x` and
`2024-01-02 03:04:05x`, TiDB reports warning 8034 where TiFlash reports
1292. The value and warning count agree.

## DATE() after an integer CAST

TiDB pushes `DATE(bigint_col)` as `Date(CastIntAsTime(bigint_col))`. With an
explicit SQL mode, the inner CAST preserves integer zero as a zero DATETIME.
`DATE()` checks the full value before discarding the time. `NO_ZERO_DATE`
rejects an all-zero value. `NO_ZERO_IN_DATE` rejects a nonzero value with
month or day zero. The statement flags determine whether a rejected value
produces NULL or raises an error.

Older requests can omit `sql_mode`. For these requests the nullable integer
to time CAST keeps its previous NULL result for zero. An explicit mode of
`0` allows the zero date. `StrictCast.DateAfterIntegerCast` covers both cases.

## Known difference for stored DATETIME values

Rounding the stored value below to `DATETIME(0)` gives TiDB an intermediate
`10000-01-01 00:00:00`. TiFlash raises a value error under both write policies
because its year formatter indexes a two-digit lookup table using `year / 100`.
Both engines return `100000101000000` for the signed integer target.
Parsing the same text directly as `DATETIME(0)` fails on a strict write and
yields NULL on a loose write in both engines. The TiDB probe uses a VARCHAR
destination to expose the intermediate value.

```sql
CREATE TEMPORARY TABLE cast_source (ts DATETIME(6));
CREATE TEMPORARY TABLE cast_result (dt VARCHAR(32), n BIGINT);
INSERT INTO cast_source VALUES ('9999-12-31 23:59:59.900000');
SET @saved_mode = @@sql_mode;
SET SESSION sql_mode = 'NO_ZERO_DATE,NO_ZERO_IN_DATE,ERROR_FOR_DIVISION_BY_ZERO';
INSERT INTO cast_result
SELECT CAST(ts AS DATETIME(0)), CAST(ts AS SIGNED) FROM cast_source;
SELECT * FROM cast_result;
SET SESSION sql_mode = @saved_mode;
DROP TEMPORARY TABLE cast_result, cast_source;
```

## Verification

The tests supply the effective statement flags and SQL mode. They cover
strict and loose writes, `ALLOW_INVALID_DATES`, zero dates, explicit offsets
and warning counts. Session time zone transitions require separate checks.

```sh
cmake-build-debug/dbms/gtests_dbms --gtest_filter='StrictCast.*:TestTidbConversion.*:TestMyTime.*:DAGContextTest.*'
```
