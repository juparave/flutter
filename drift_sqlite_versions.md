---
title: Drift and SQLite
parent: Features and UI
---

[back](README.md)

# Drift & SQLite Versions: Bundle Your Own SQLite

Drift generates modern SQL. If the app runs on the **OS copy** of SQLite
(`drift_sqflite`, or `sqflite` directly), that SQL only works on devices whose
system SQLite is new enough. Tests pass because they run on the desktop SQLite
(`NativeDatabase.memory()`), which is recent.

## Symptom

A production-only crash, usually on older or low-end Android phones:

```
SqfliteDatabaseException: DatabaseException(near "ON": syntax error (code 1 SQLITE_ERROR):
, while compiling: INSERT INTO "t" (...) VALUES (?, ?) ON CONFLICT("id") DO UPDATE SET ...
```

The key signs are `near "<keyword>": syntax error` and `while compiling`. The
statement is valid SQL, but this SQLite is too old to parse it. The error happens
when the statement is **compiled**, so it fails every time, even when there would
be no conflict.

## Root cause

Android's bundled SQLite is fixed per OS release and never updated
([official table](https://developer.android.com/reference/android/database/sqlite/package-summary)):

| Android | API | System SQLite |
|---|---|---|
| 8.0 / 8.1 | 26 / 27 | 3.18 / 3.19 |
| 9, 10 | 28, 29 | **3.22** |
| 11 | 30 | 3.28 |
| 12 / 13 | 31–33 | 3.32 |
| 14 | 34 | 3.39 |
| 15 | 35 | 3.44 |

Device vendors sometimes ship other builds, so check the table above against
Sentry device data rather than trusting it.

## SQL that needs a newer SQLite

| Feature | Min SQLite | Drift API that emits it |
|---|---|---|
| `ON CONFLICT ... DO UPDATE` (UPSERT) | 3.24 | `insertOnConflictUpdate`, `insertAllOnConflictUpdate`, `InsertMode`/`onConflict: DoUpdate(...)` |
| `ALTER TABLE ... RENAME COLUMN` | 3.25 | `m.renameColumn` / `TableMigration` |
| Window functions (`OVER (...)`) | 3.25 | `WindowFunctionExpression`, custom SQL |
| Generated columns | 3.31 | `generatedAs(...)` |
| `iif()` | 3.32 | custom SQL |
| `RETURNING` | 3.35 | `insertReturning`, `.returning()`, `writeReturning`, `goAndReturn` |
| `ALTER TABLE ... DROP COLUMN` | 3.35 | `m.dropColumn` |
| `STRICT` tables | 3.37 | `isStrict => true` |
| `->` / `->>` JSON operators | 3.38 | custom SQL |

## The fix: bundle SQLite

Use `drift_flutter`. It pulls in `sqlite3_flutter_libs`, which bundles a
current `libsqlite3.so` into the APK and IPA, so every device runs the same
SQLite as your tests. The cost is about 1.5 MB per Android ABI.

```yaml
dependencies:
  drift: ^2.20.0
  drift_flutter: ^0.2.8
  # drift_sqflite: remove
```

### Keep the existing database file (important)

`drift_sqflite` keeps the file in **sqflite's databases folder**
(`/data/data/<pkg>/databases/` on Android). `driftDatabase()` defaults to the
**app documents directory**, so with the default, upgrading users open an empty
database and lose unsynced data. Point it at the old file:

```dart
import 'package:drift_flutter/drift_flutter.dart';
import 'package:path/path.dart' as p;
import 'package:sqflite/sqflite.dart' show getDatabasesPath;

QueryExecutor _openConnection() {
  return driftDatabase(
    name: 'db',
    native: DriftNativeOptions(
      // Same file drift_sqflite used: SqfliteQueryExecutor.inDatabaseFolder(path: 'db.sqlite')
      databasePath: () async => p.join(await getDatabasesPath(), 'db.sqlite'),
    ),
  );
}
```

Why this upgrade is safe:

- Both executors store the schema version in `PRAGMA user_version`, so drift's
  `MigrationStrategy` sees the same version and doesn't run `onCreate` again.
- The SQLite file format is compatible across versions, so the newer bundled
  library opens files written by 3.22 without any conversion.
- Keep `sqflite` as a direct dependency only for `getDatabasesPath()`.
  Alternatively, hard-code the per-platform path and drop it.
- `driftDatabase` runs queries on a background isolate. `logStatements` is not
  exposed. If you need it, use `.interceptWith(...)`.

Check the upgrade on a real device: install the **old** build, create data
(especially pending sync rows), install the new build **over** it, and confirm
the data is still there.

## If you can't bundle yet: stopgaps

- Replace `insertOnConflictUpdate` with `insert(..., mode: InsertMode.insertOrReplace)`.
  ⚠️ `REPLACE` **deletes then re-inserts** the row. That fires `ON DELETE CASCADE`
  on child rows (when `PRAGMA foreign_keys = ON`), fires delete triggers, and
  resets columns you didn't set to their defaults. Only use it on rows that
  nothing depends on.
- If the key is a fresh UUID, it can't conflict, so use a plain `insert()`.
- Replace `insertReturning` with an insert followed by a select.

## Related trap: catch blocks that swallow SQL errors

```dart
try {
  final r = Model.fromJson(json);
  await db.into(db.items).insertOnConflictUpdate(...); // throws on old SQLite
} catch (e) {
  debugPrint('parse error: $e'); // hides the DB error
}
// ...transaction commits empty, then the legacy source data is deleted
```

In a one-shot migration from SharedPreferences to Drift, this code **loses
data**: the inserts fail quietly and the cleanup step deletes the source anyway.
Keep the `try` around parsing only, and let database errors propagate so the
transaction rolls back and the migration retries on the next launch.

## Regression tests

Simulate old SQLite in tests with an interceptor, because the desktop SQLite
accepts everything:

```dart
class LegacySqliteInterceptor extends QueryInterceptor {
  @override
  Future<int> runInsert(QueryExecutor e, String sql, List<Object?> args) {
    if (sql.toUpperCase().contains('ON CONFLICT')) {
      throw StateError('UPSERT is unsupported on legacy SQLite');
    }
    return e.runInsert(sql, args);
  }
}

db = AppDatabase.forTesting(
  NativeDatabase.memory().interceptWith(LegacySqliteInterceptor()),
);
```

Once SQLite is bundled, the interceptor is optional. It still helps if the app
ever goes back to a system-SQLite executor.

## Case study

ATMFresh 1.7.9: a sync merge path crashed on a Redmi 9T (Android 10, SQLite
3.22) with `near "ON": syntax error`. The same pattern had silently emptied a
SharedPreferences to Drift store-check migration and broken product catalog
caching on those devices. It was fixed by replacing the upserts and then
switching `drift_sqflite` to `drift_flutter` with the database path kept.
