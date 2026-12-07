---
title: PocketBase relations
parent: Features and UI
---

# PocketBase Expand Field Migration Guide

**Version:** 1.0
**Date:** 2026-01-02
**Target:** WineLoyalty Development Team
**Applies to:** PocketBase v0.23.0+

## Table of Contents

- [Executive Summary](#executive-summary)
- [Why Expand Was Deprecated](#why-expand-was-deprecated)
- [Migration Overview](#migration-overview)
- [Dart SDK Migration](#dart-sdk-migration)
- [TypeScript/JavaScript SDK Migration](#typescriptjavascript-sdk-migration)
- [Go Backend Migration](#go-backend-migration)
- [Common Migration Patterns](#common-migration-patterns)
- [Type Safety Best Practices](#type-safety-best-practices)
- [Error Handling](#error-handling)
- [Gotchas and Edge Cases](#gotchas-and-edge-cases)
- [Testing Your Migration](#testing-your-migration)
- [References](#references)

---

## Executive Summary

PocketBase v0.23.0 introduced a **unified record accessor pattern** that deprecates direct access to the `expand` field in favor of the more generic `get<T>(keyPath)` method. This change provides:

- **Unified API**: Single method for accessing both regular fields and expanded relations
- **Type safety**: Generic typing with `get<T>()` for better compile-time checks
- **Dot-notation**: Cleaner syntax for nested data access
- **Null safety**: Built-in default value handling

**Impact on WineLoyalty:**
- **Flutter App**: 3 files with `record.expand` usage
- **Angular Dashboard**: No direct `record.expand` usage (uses client SDK expand parameter)
- **Go Backend**: 7 files using `ExpandRecord()` and `ExpandedOne()`/`ExpandedAll()` (still supported)

**Action Required:** Update Dart SDK usage to use `get<T>()` method instead of direct `expand` field access.

---

## Why Expand Was Deprecated

### The Problem with `expand`

The `expand` field in PocketBase record models was a `Map<String, List<RecordModel>>` that created several issues:

1. **Inconsistent API**: Different accessors for regular fields vs. expanded relations
2. **Type ambiguity**: Relations could be single or multiple, causing confusion
3. **Verbose syntax**: Deep nesting required multiple null checks
4. **Poor type safety**: No compile-time guarantees about expanded structure

### The Solution: `get<T>(keyPath)`

The new `get<T>()` method provides:

```dart
// Old way (verbose, error-prone)
final email = record.expand['user']?[0]?.data['email'] as String?;

// New way (concise, type-safe)
final email = record.get<String>('expand.user.email', 'N/A');
```

**Key advantages:**
- Single method for all data access
- Generic type parameter for type safety
- Built-in default values
- Dot-notation for nested paths
- Automatic handling of single vs. multiple relations

---

## Migration Overview

### SDK-Specific Changes

| SDK | Change Required | Severity | Affected Code |
|-----|----------------|----------|---------------|
| **Dart** | ✅ Required | High | `record.expand[...]` → `record.get<T>('expand...')` |
| **TypeScript/JS** | ⚠️ Optional | Low | `record.expand` still available but discouraged |
| **Go** | ✅ Different API | Medium | Use `ExpandedOne()` / `ExpandedAll()` (already correct) |

### Migration Strategy

1. **Identify usage**: Search for `record.expand` in your codebase
2. **Categorize patterns**: Single relation, multiple relations, nested relations
3. **Apply transformations**: Use appropriate `get<T>()` pattern
4. **Test thoroughly**: Verify expanded data is correctly accessed
5. **Update tests**: Ensure mocks and fixtures use new patterns

---

## Dart SDK Migration

### Basic Pattern

**Accessing Expanded Single Relations**

```dart
// ❌ OLD: Direct expand access
final userRecord = record.expand['user']?[0];
final userName = userRecord?.data['name'] as String?;

// ✅ NEW: Using get<T>()
final userRecord = record.get<RecordModel>('expand.user');
final userName = record.get<String>('expand.user.name', 'Unknown');
```

**Accessing Expanded Multiple Relations**

```dart
// ❌ OLD: Direct expand access
final staffRecords = record.expand['staffs_via_restaurant_id'] ?? [];
final staffList = staffRecords.map((r) => Staff.fromJson(r.toJson())).toList();

// ✅ NEW: Using get<T>()
final staffRecords = record.get<List<RecordModel>>('expand.staffs_via_restaurant_id', []);
final staffList = staffRecords.map((r) => Staff.fromJson(r.toJson())).toList();
```

### WineLoyalty-Specific Examples

#### Example 1: Restaurant Repository - Staff Expansion

**File:** `app/lib/src/features/restaurant/data/restaurant_repository.dart`

```dart
Future<List<Restaurant>> getRestaurantsWithStaff() async {
  final records = await _pb
      .collection(collection)
      .getFullList(
        expand: 'staffs_via_restaurant_id.user_id, restaurant_product_via_restaurant_id.product_id',
      );

  final restaurants = records.map((record) {
    var restaurant = Restaurant.fromJson(record.toJson());

    // ❌ OLD: Direct expand access
    // final staffs = record.expand['staffs_via_restaurant_id']?.map((r) {
    //   var staff = Staff.fromJson(r.toJson());
    //   var userJson = r.expand['user_id']?[0].toJson();
    //   ...
    // }) ?? [];

    // ✅ NEW: Using get<T>()
    final staffRecords = record.get<List<RecordModel>>(
      'expand.staffs_via_restaurant_id',
      []
    );

    final staffs = staffRecords.map((r) {
      var staff = Staff.fromJson(r.toJson());

      // Nested expansion
      final userRecord = r.get<RecordModel>('expand.user_id');
      if (userRecord != null) {
        var userJson = userRecord.toJson();

        // Handle email visibility
        if (userRecord.get<bool>('emailVisibility', false) == false) {
          userJson['email'] = '';
        }

        staff = staff.copyWith(user: AppUser.fromJson(userJson));
      }

      return staff;
    }).toList();

    restaurant = restaurant.copyWith(staff: staffs);

    // ❌ OLD: Product junction access
    // final junction = record.expand['restaurant_product_via_restaurant_id'];

    // ✅ NEW: Using get<T>()
    final junctionRecords = record.get<List<RecordModel>>(
      'expand.restaurant_product_via_restaurant_id',
      []
    );

    if (junctionRecords.isEmpty) {
      return restaurant;
    }

    final products = junctionRecords.map((r) {
      final productRecord = r.get<RecordModel>('expand.product_id');
      return Product.fromJson(productRecord!.toJson());
    }).toList();

    restaurant = restaurant.copyWith(products: products);
    return restaurant;
  }).toList();

  return restaurants;
}
```

#### Example 2: Authentication Repository - User Roles

**File:** `app/lib/src/features/authentication/data/pocketbase_auth_repository.dart`

```dart
Future<List<String>> getUserRoles() async {
  final userID = _pb.authStore.model?.id;
  if (userID == null) return [];

  final record = await _pb
      .collection('users')
      .getOne(userID, expand: 'roles');

  // ❌ OLD: Direct expand access
  // final roles = record.expand['roles']?.map<String>((r) {
  //   return r.data['name'];
  // }) ?? [];

  // ✅ NEW: Using get<T>()
  final roleRecords = record.get<List<RecordModel>>('expand.roles', []);
  final roles = roleRecords.map<String>((r) {
    return r.get<String>('name', 'user');
  }).toList();

  return roles;
}
```

#### Example 3: Handling Optional Expansions

```dart
Future<Restaurant?> getRestaurant(String id) async {
  try {
    final record = await _pb
        .collection(collection)
        .getOne(
          id,
          expand: 'restaurant_product_via_restaurant_id.product_id',
        );

    var restaurant = Restaurant.fromJson(record.toJson());

    // ❌ OLD: Manual null checking
    // final junction = record.expand['restaurant_product_via_restaurant_id'];
    // if (junction == null) {
    //   return restaurant;
    // }

    // ✅ NEW: Using get<T>() with default empty list
    final junctionRecords = record.get<List<RecordModel>>(
      'expand.restaurant_product_via_restaurant_id',
      []
    );

    // Empty list check is cleaner
    if (junctionRecords.isEmpty) {
      return restaurant;
    }

    final products = junctionRecords
        .map((r) {
          final productRecord = r.get<RecordModel>('expand.product_id');
          return productRecord != null
              ? Product.fromJson(productRecord.toJson())
              : null;
        })
        .whereType<Product>() // Filter out nulls
        .toList();

    restaurant = restaurant.copyWith(products: products);
    return restaurant;
  } catch (e) {
    logger.error('Error fetching restaurant', error: e);
    return null;
  }
}
```

### Type Safety Patterns

```dart
// Type-safe extraction with compile-time checking
T? getExpandedField<T>(RecordModel record, String path, [T? defaultValue]) {
  try {
    return record.get<T>(path, defaultValue);
  } catch (e) {
    logger.warning('Failed to extract $path: $e');
    return defaultValue;
  }
}

// Usage
final email = getExpandedField<String>(record, 'expand.user.email', 'no-email@example.com');
final points = getExpandedField<int>(record, 'expand.loyalty.points', 0);
final tags = getExpandedField<List<String>>(record, 'expand.product.tags', []);
```

---

## TypeScript/JavaScript SDK Migration

### Current State (Angular Dashboard)

The Angular codebase **does not use direct `record.expand` access**. Instead, it uses the `expand` parameter in API calls:

```typescript
// angular/src/app/services/base.service.ts
getAll(getAllOptions?: getAllOptions): Observable<T[]> {
  const options: RecordFullListOptions = {
    requestKey: new Date().getMilliseconds().toString(),
    sort: '-created',
  };

  if (getAllOptions?.expand) {
    options.expand = getAllOptions.expand;  // ✅ Correct usage
  }

  return defer(() =>
    from(this.pb.collection(this.collection).getFullList<T>(options))
  );
}
```

**No migration required** for Angular code. The `expand` parameter in query options remains unchanged.

### If You Were Using `record.expand` (For Reference)

```typescript
// ❌ OLD: Direct expand access (if you were doing this)
const user = record.expand?.['user']?.[0];
const email = user?.email;

// ✅ NEW: Access via typed interface (recommended)
interface UserRecord {
  id: string;
  name: string;
  email: string;
  expand?: {
    roles?: RoleRecord[];
  };
}

const record = await pb.collection('users').getOne<UserRecord>(id, {
  expand: 'roles'
});

// Still access via expand in TypeScript SDK (v0.21+)
const roles = record.expand?.roles ?? [];
```

### Type Safety with TypeScript

For better type safety, consider using code generation tools:

```bash
# Install pocketbase-typegen
npm install -D pocketbase-typegen

# Generate types from your PocketBase schema
npx pocketbase-typegen --url http://localhost:8090
```

This generates fully typed interfaces:

```typescript
// Generated types (example)
export interface UsersResponse {
  id: string;
  name: string;
  email: string;
  roles: string[]; // Relation field IDs
  expand?: {
    roles?: RolesResponse[];
  };
}

// Usage with full type safety
const user = await pb.collection('users').getOne<UsersResponse>(id, {
  expand: 'roles'
});

// TypeScript knows the exact structure
const roleNames = user.expand?.roles?.map(r => r.name) ?? [];
```

---

## Go Backend Migration

### Current State

The Go backend **uses the correct API** and does not need migration. PocketBase Go SDK provides different methods:

```go
// ✅ Correct: Using ExpandRecord (still supported)
userRecord, err := app.PB.Dao().FindRecordById("users", userID)
if err != nil {
    return err
}

// Expand the record
if errs := app.PB.Dao().ExpandRecord(userRecord, []string{"roles"}, nil); len(errs) > 0 {
    return fmt.Errorf("failed to expand roles")
}

// Access expanded relations
rolesRecords := userRecord.ExpandedAll("roles")
roles := make([]string, len(rolesRecords))
for idx, role := range rolesRecords {
    roles[idx] = role.GetString("name")
}
```

### Go SDK Best Practices

#### Single Relation Access

```go
// File: server/cmd/web/handlers/loyalty_points.go

// ✅ Correct: ExpandedOne for single relations
record, err := app.PB.Dao().FindRecordById("loyalty_points", id)
if err != nil {
    return err
}

// Expand restaurant relation
if errs := app.PB.Dao().ExpandRecord(record, []string{"restaurant_id"}, nil); len(errs) > 0 {
    return fmt.Errorf("expand failed")
}

// Access single expanded record
restaurant := record.ExpandedOne("restaurant_id")
if restaurant != nil {
    restaurantName := restaurant.GetString("name")
}
```

#### Multiple Relations Access

```go
// ✅ Correct: ExpandedAll for multiple relations
userRecord, err := app.PB.Dao().FindRecordById("users", userID)
if err != nil {
    return err
}

// Expand roles relation
if errs := app.PB.Dao().ExpandRecord(userRecord, []string{"roles"}, nil); len(errs) > 0 {
    return err
}

// Access multiple expanded records
rolesRecords := userRecord.ExpandedAll("roles")
for _, role := range rolesRecords {
    roleName := role.GetString("name")
    // Process role...
}
```

#### Batch Expansion

```go
// ✅ Correct: ExpandRecords for multiple records
records, err := app.PB.Dao().FindRecordsByFilter(
    "loyalty_points",
    "status = 'pending'",
    "-created",
    50,
    0,
    nil,
)

// Expand all records at once (more efficient)
if errs := app.PB.Dao().ExpandRecords(
    records,
    []string{"user_id", "restaurant_id"},
    nil,
); len(errs) > 0 {
    app.Log.Error("Batch expand failed", "errors", errs)
}

// Access expanded data
for _, record := range records {
    user := record.ExpandedOne("user_id")
    restaurant := record.ExpandedOne("restaurant_id")

    if user != nil && restaurant != nil {
        userName := user.GetString("name")
        restaurantName := restaurant.GetString("name")
        // Process...
    }
}
```

### Type-Safe Field Access

```go
// Helper function for safe field extraction
func getExpandedString(record *models.Record, relation string, field string, defaultVal string) string {
    expanded := record.ExpandedOne(relation)
    if expanded == nil {
        return defaultVal
    }
    return expanded.GetString(field)
}

// Usage
restaurantName := getExpandedString(record, "restaurant_id", "name", "Unknown")
```

---

## Common Migration Patterns

### Pattern 1: Single Relation with Nested Fields

```dart
// Accessing: record → user → email

// ❌ OLD
final userRecords = record.expand['user'];
final email = userRecords?[0]?.data['email'] as String? ?? 'N/A';

// ✅ NEW
final email = record.get<String>('expand.user.email', 'N/A');
```

### Pattern 2: Multiple Relations (Array)

```dart
// Accessing: record → products (array)

// ❌ OLD
final productRecords = record.expand['products_via_restaurant_id'] ?? [];
final products = productRecords.map((r) => Product.fromJson(r.toJson())).toList();

// ✅ NEW
final productRecords = record.get<List<RecordModel>>('expand.products_via_restaurant_id', []);
final products = productRecords.map((r) => Product.fromJson(r.toJson())).toList();
```

### Pattern 3: Junction Table Expansion

```dart
// Accessing: restaurant → restaurant_product (junction) → product

// ❌ OLD
final junction = record.expand['restaurant_product_via_restaurant_id'];
if (junction != null) {
  final products = junction.map((j) {
    final product = j.expand['product_id']?[0];
    return Product.fromJson(product!.toJson());
  }).toList();
}

// ✅ NEW
final junctionRecords = record.get<List<RecordModel>>(
  'expand.restaurant_product_via_restaurant_id',
  []
);

final products = junctionRecords
    .map((j) {
      final product = j.get<RecordModel>('expand.product_id');
      return product != null ? Product.fromJson(product.toJson()) : null;
    })
    .whereType<Product>()
    .toList();
```

### Pattern 4: Conditional Expansion Check

```dart
// Check if expansion exists before processing

// ❌ OLD
if (record.expand.containsKey('user')) {
  final users = record.expand['user'];
  if (users != null && users.isNotEmpty) {
    // Process users
  }
}

// ✅ NEW
final users = record.get<List<RecordModel>>('expand.user', []);
if (users.isNotEmpty) {
  // Process users - cleaner null safety
}
```

### Pattern 5: Deep Nesting (3+ Levels)

```dart
// Accessing: order → items → product → category

// ❌ OLD
final items = record.expand['items_via_order_id'] ?? [];
for (var item in items) {
  final productRecords = item.expand['product_id'];
  if (productRecords != null && productRecords.isNotEmpty) {
    final categoryRecords = productRecords[0].expand['category_id'];
    final categoryName = categoryRecords?[0]?.data['name'];
  }
}

// ✅ NEW
final items = record.get<List<RecordModel>>('expand.items_via_order_id', []);
for (var item in items) {
  final categoryName = item.get<String>('expand.product_id.category_id.name', 'Uncategorized');
  // Much cleaner!
}
```

---

## Type Safety Best Practices

### 1. Use Generic Type Parameters

```dart
// ✅ GOOD: Explicit type parameter
final points = record.get<int>('expand.loyalty.points', 0);
final tags = record.get<List<String>>('expand.product.tags', []);
final user = record.get<RecordModel>('expand.user');

// ❌ BAD: No type parameter (loses type safety)
final points = record.get('expand.loyalty.points', 0);  // Returns dynamic
```

### 2. Always Provide Default Values

```dart
// ✅ GOOD: Default value prevents null issues
final email = record.get<String>('expand.user.email', 'no-email@example.com');
final roles = record.get<List<RecordModel>>('expand.roles', []);

// ⚠️ CAUTION: No default = nullable return
final email = record.get<String>('expand.user.email');  // String?
if (email != null) {
  // Must null-check
}
```

### 3. Create Typed Extraction Helpers

```dart
// app/lib/src/utils/record_helpers.dart

extension RecordExpandHelpers on RecordModel {
  /// Safely extract expanded single relation
  T? getExpanded<T>(String relation, String field, [T? defaultValue]) {
    try {
      return get<T>('expand.$relation.$field', defaultValue);
    } catch (e) {
      logger.warning('Failed to get expand.$relation.$field: $e');
      return defaultValue;
    }
  }

  /// Extract expanded record model
  RecordModel? getExpandedRecord(String relation) {
    return get<RecordModel>('expand.$relation');
  }

  /// Extract expanded record list
  List<RecordModel> getExpandedRecords(String relation) {
    return get<List<RecordModel>>('expand.$relation', []);
  }
}

// Usage
final email = record.getExpanded<String>('user', 'email', 'N/A');
final userRecord = record.getExpandedRecord('user');
final roles = record.getExpandedRecords('roles');
```

### 4. Use Dart Extension Methods

```dart
// Create domain-specific extensions
extension LoyaltyPointRecordExtension on RecordModel {
  AppUser? get expandedUser {
    final userRecord = get<RecordModel>('expand.user_id');
    return userRecord != null ? AppUser.fromJson(userRecord.toJson()) : null;
  }

  Restaurant? get expandedRestaurant {
    final restaurantRecord = get<RecordModel>('expand.restaurant_id');
    return restaurantRecord != null
        ? Restaurant.fromJson(restaurantRecord.toJson())
        : null;
  }

  String get userName => get<String>('expand.user_id.name', 'Unknown');
  String get restaurantName => get<String>('expand.restaurant_id.name', 'Unknown');
}

// Usage in validation screen
final point = ValidationPointDetails(
  id: record.id,
  userName: record.userName,
  restaurantName: record.restaurantName,
  user: record.expandedUser,
  restaurant: record.expandedRestaurant,
);
```

---

## Error Handling

### 1. Handle Missing Expansions Gracefully

```dart
try {
  final records = await _pb
      .collection('restaurants')
      .getFullList(expand: 'staffs_via_restaurant_id.user_id');

  for (var record in records) {
    final staffRecords = record.get<List<RecordModel>>(
      'expand.staffs_via_restaurant_id',
      [], // Default to empty list
    );

    if (staffRecords.isEmpty) {
      logger.warning('Restaurant ${record.id} has no staff');
      continue;
    }

    // Process staff...
  }
} on ClientException catch (e) {
  logger.error('Failed to fetch restaurants with staff', error: e);
  throw RepositoryException('Unable to load restaurants');
}
```

### 2. Validate Expansion Success

```dart
// Check if expansion actually happened
Future<Restaurant?> getRestaurantWithStaff(String id) async {
  try {
    final record = await _pb
        .collection('restaurants')
        .getOne(id, expand: 'staffs_via_restaurant_id.user_id');

    var restaurant = Restaurant.fromJson(record.toJson());

    // Verify expansion occurred
    final staffRecords = record.get<List<RecordModel>>(
      'expand.staffs_via_restaurant_id',
      [],
    );

    if (staffRecords.isEmpty) {
      // This could mean either:
      // 1. No staff for this restaurant (valid)
      // 2. Expansion failed (error)
      // Check original record to distinguish
      final staffIds = record.get<List<String>>('staffs_via_restaurant_id', []);

      if (staffIds.isNotEmpty) {
        logger.error('Expansion failed for restaurant $id');
        throw RepositoryException('Failed to expand staff relations');
      }
    }

    // Process staff...
    return restaurant.copyWith(staff: processStaff(staffRecords));

  } catch (e) {
    logger.error('Error fetching restaurant', error: e);
    return null;
  }
}
```

### 3. Type Conversion Errors

```dart
// Handle type mismatches safely
T? safeCast<T>(dynamic value, T defaultValue) {
  try {
    return value as T;
  } catch (e) {
    logger.warning('Type cast failed for $value to ${T.toString()}');
    return defaultValue;
  }
}

// Usage
final points = safeCast<int>(
  record.get('expand.loyalty.points'),
  0
);
```

---

## Gotchas and Edge Cases

### 1. Single vs Multiple Relations

**Problem:** PocketBase returns single relations as a single RecordModel, but `expand` field always used arrays.

```dart
// Given schema:
// - user_id: single relation
// - roles: multiple relation

// ❌ OLD: Always an array in expand
final userArray = record.expand['user_id'];  // List<RecordModel>?
final user = userArray?[0];  // Need to index [0]

// ✅ NEW: Type matches relation type
final user = record.get<RecordModel>('expand.user_id');  // RecordModel?
final roles = record.get<List<RecordModel>>('expand.roles', []);  // List<RecordModel>
```

**Solution:** Use the correct generic type based on relation cardinality.

### 2. Null vs Empty Lists

```dart
// ❌ PROBLEM: Null check vs empty check
final staffs = record.get<List<RecordModel>>('expand.staffs_via_restaurant_id');
if (staffs != null) {  // Could be empty list!
  // This doesn't check for empty
}

// ✅ SOLUTION: Always provide default empty list
final staffs = record.get<List<RecordModel>>('expand.staffs_via_restaurant_id', []);
if (staffs.isNotEmpty) {
  // Now checking for actual content
}
```

### 3. Junction Table Double Expansion

**Problem:** Junction tables require expanding twice (junction → related record).

```dart
// Schema: restaurant → restaurant_product (junction) → product

// ❌ CONFUSING: Nested expand paths
final junctions = record.get<List<RecordModel>>(
  'expand.restaurant_product_via_restaurant_id', []
);

for (var junction in junctions) {
  // Need to expand again on junction record
  final product = junction.get<RecordModel>('expand.product_id');
}

// ✅ CLEARER: Use helper function
List<Product> extractProducts(RecordModel restaurantRecord) {
  final junctions = restaurantRecord.get<List<RecordModel>>(
    'expand.restaurant_product_via_restaurant_id',
    [],
  );

  return junctions
      .map((j) => j.get<RecordModel>('expand.product_id'))
      .whereType<RecordModel>()
      .map((r) => Product.fromJson(r.toJson()))
      .toList();
}
```

### 4. Array Index Access

**Problem:** Cannot use array index notation in dot-notation paths.

```dart
// ❌ DOESN'T WORK: Cannot index in path
final firstRole = record.get<String>('expand.roles[0].name');

// ✅ SOLUTION: Get list first, then index
final roles = record.get<List<RecordModel>>('expand.roles', []);
final firstName = roles.isNotEmpty ? roles[0].get<String>('name', 'N/A') : 'N/A';

// Or use firstWhere
final firstName = roles
    .map((r) => r.get<String>('name', ''))
    .firstWhere((name) => name.isNotEmpty, orElse: () => 'N/A');
```

### 5. Expand Parameter Format

**Problem:** Forgetting correct expand format for nested expansions.

```dart
// ❌ WRONG: Using dot notation in expand parameter
final records = await _pb.collection('restaurants').getFullList(
  expand: 'staffs_via_restaurant_id.expand.user_id',  // Wrong!
);

// ✅ CORRECT: Dot notation for nesting, no 'expand' in parameter
final records = await _pb.collection('restaurants').getFullList(
  expand: 'staffs_via_restaurant_id.user_id',  // Correct
);

// Then access with 'expand' prefix in get()
final userName = record.get<String>('expand.staffs_via_restaurant_id.user_id.name');
```

### 6. Case Sensitivity in Paths

```dart
// ❌ CASE MISMATCH
final email = record.get<String>('expand.User.Email');  // Wrong case

// ✅ EXACT MATCH REQUIRED
final email = record.get<String>('expand.user.email');  // Matches schema
```

### 7. Recursive Expansions

**Problem:** Cannot expand infinitely (A → B → A).

```dart
// Given circular relation: user.created_by → user

// ❌ DOESN'T WORK: Circular expansion
final records = await _pb.collection('users').getFullList(
  expand: 'created_by.created_by.created_by',  // Stops at depth limit
);

// ✅ SOLUTION: Limit depth and handle manually
final records = await _pb.collection('users').getFullList(
  expand: 'created_by',  // Only one level
);

for (var record in records) {
  final creator = record.get<RecordModel>('expand.created_by');
  if (creator != null) {
    // Manually fetch next level if needed
    final creatorOfCreator = await _pb
        .collection('users')
        .getOne(creator.id, expand: 'created_by');
  }
}
```

---

## Testing Your Migration

### Unit Test Examples

```dart
// test/features/restaurant/data/restaurant_repository_test.dart

void main() {
  group('RestaurantRepository', () {
    late MockPocketBase mockPb;
    late RestaurantRepository repository;

    setUp(() {
      mockPb = MockPocketBase();
      repository = RestaurantRepository(mockPb, MockDio());
    });

    test('getRestaurantsWithStaff extracts expanded staff correctly', () async {
      // Arrange
      final mockRecord = RecordModel(data: {
        'id': 'rest123',
        'name': 'Test Restaurant',
        'expand': {
          'staffs_via_restaurant_id': [
            {
              'id': 'staff1',
              'role': 'waiter',
              'expand': {
                'user_id': {
                  'id': 'user1',
                  'name': 'John Doe',
                  'email': 'john@example.com',
                  'emailVisibility': true,
                }
              }
            }
          ]
        }
      });

      when(mockPb.collection('restaurants').getFullList(any))
          .thenAnswer((_) async => [mockRecord]);

      // Act
      final restaurants = await repository.getRestaurantsWithStaff();

      // Assert
      expect(restaurants.length, 1);
      expect(restaurants[0].staff.length, 1);
      expect(restaurants[0].staff[0].user?.name, 'John Doe');
      expect(restaurants[0].staff[0].user?.email, 'john@example.com');
    });

    test('handles missing expansion gracefully', () async {
      // Arrange - record without expansion
      final mockRecord = RecordModel(data: {
        'id': 'rest123',
        'name': 'Test Restaurant',
        // No expand field
      });

      when(mockPb.collection('restaurants').getFullList(any))
          .thenAnswer((_) async => [mockRecord]);

      // Act
      final restaurants = await repository.getRestaurantsWithStaff();

      // Assert
      expect(restaurants.length, 1);
      expect(restaurants[0].staff, isEmpty);  // Should default to empty list
    });
  });
}
```

### Integration Test Checklist

- [ ] Test with actual PocketBase instance
- [ ] Verify single relation expansion
- [ ] Verify multiple relation expansion
- [ ] Verify nested (2+ level) expansion
- [ ] Test missing/null expansions
- [ ] Test empty expansion results
- [ ] Verify junction table double expansion
- [ ] Test with various data types (string, int, bool, list)
- [ ] Verify error handling for malformed data

### Manual Testing Scenarios

1. **Single Relation Test**
   ```dart
   // Fetch user with role expansion
   final user = await pb.collection('users').getOne(userId, expand: 'role_id');
   final roleName = user.get<String>('expand.role_id.name', 'N/A');
   print('Role: $roleName');  // Should print role name
   ```

2. **Multiple Relations Test**
   ```dart
   // Fetch user with multiple roles
   final user = await pb.collection('users').getOne(userId, expand: 'roles');
   final roleRecords = user.get<List<RecordModel>>('expand.roles', []);
   print('Role count: ${roleRecords.length}');  // Should print count
   ```

3. **Nested Expansion Test**
   ```dart
   // Fetch restaurant with staff and their users
   final restaurant = await pb.collection('restaurants').getOne(
     restaurantId,
     expand: 'staffs_via_restaurant_id.user_id',
   );
   final staffs = restaurant.get<List<RecordModel>>('expand.staffs_via_restaurant_id', []);
   for (var staff in staffs) {
     final userName = staff.get<String>('expand.user_id.name', 'Unknown');
     print('Staff: $userName');
   }
   ```

---

## References

### Official Documentation

- [PocketBase v0.23.0 Go Migration Guide](https://pocketbase.io/v023upgrade/go/)
- [PocketBase Go SDK - Record Operations](https://pocketbase.io/docs/go-records/)
- [PocketBase Dart SDK - RecordModel Source](https://github.com/pocketbase/dart-sdk/blob/master/lib/src/dtos/record_model.dart)
- [PocketBase Expanding Relations](https://pocketbase.io/docs/expanding-relations)

### Community Resources

- [PocketBase Dart SDK Changelog](https://pub.dev/packages/pocketbase/changelog)
- [PocketBase GitHub Discussions](https://github.com/pocketbase/pocketbase/discussions)
- [PocketBase JS SDK Releases](https://github.com/pocketbase/js-sdk/releases)

### Type Safety Tools

- [pocketbase-typegen](https://www.npmjs.com/package/pocketbase-typegen) - TypeScript type generator
- [@tigawanna/typed-pocketbase](https://www.npmjs.com/package/@tigawanna/typed-pocketbase) - Typed PocketBase with Zod

### WineLoyalty Documentation

- `/CLAUDE.md` - Main project guide
- `/docs/points-and-leaderboard-system.md` - Loyalty points system
- `/docs/qr-scanning-system.md` - QR scanning workflows
- `/docs/routing-and-deeplinks.md` - Navigation architecture

---

## Migration Checklist

Use this checklist to track your migration progress:

### Dart SDK (Flutter App)

- [ ] Identify all `record.expand` usage (search: `record.expand[`)
- [ ] Review Restaurant Repository (`restaurant_repository.dart`)
  - [ ] Update `getRestaurantsWithStaff()` method
  - [ ] Update `getRestaurant()` method
  - [ ] Test staff expansion
  - [ ] Test product expansion via junction
- [ ] Review Authentication Repository (`pocketbase_auth_repository.dart`)
  - [ ] Update `getUserRoles()` method
  - [ ] Test role expansion
- [ ] Run tests: `flutter test`
- [ ] Run build runner: `dart run build_runner build`
- [ ] Manual testing with actual backend
- [ ] Update any mocks in test files

### TypeScript SDK (Angular Dashboard)

- [ ] Verify no direct `record.expand` usage (already compliant)
- [ ] Optional: Add pocketbase-typegen for type safety
- [ ] Document expand patterns in service layer
- [ ] Add type interfaces for common expansions

### Go Backend

- [ ] Verify using `ExpandRecord()` and `ExpandRecords()` (already correct)
- [ ] Ensure using `ExpandedOne()` for single relations
- [ ] Ensure using `ExpandedAll()` for multiple relations
- [ ] Add error handling for expansion failures
- [ ] Test batch expansions

### Documentation

- [x] Create migration guide (this document)
- [ ] Update team wiki with new patterns
- [ ] Add examples to code review guidelines
- [ ] Create training session for team

### Quality Assurance

- [ ] All unit tests passing
- [ ] All integration tests passing
- [ ] Manual QA on staging environment
- [ ] Performance testing (expansion depth)
- [ ] Error scenario testing

---

## Conclusion

Migrating from `expand` to `get<T>(keyPath)` is a straightforward process that brings significant benefits in code clarity, type safety, and maintainability. The WineLoyalty codebase has minimal migration surface area:

- **Flutter App:** 3 files requiring updates
- **Angular Dashboard:** No changes needed (already using correct patterns)
- **Go Backend:** No changes needed (uses different API)

By following this guide and using the provided patterns, you can confidently migrate your code to the new PocketBase best practices.

For questions or issues during migration, consult the [PocketBase GitHub Discussions](https://github.com/pocketbase/pocketbase/discussions) or reach out to the WineLoyalty team.

---

**Document Version:** 1.0
**Last Updated:** 2026-01-02
**Maintainer:** WineLoyalty Development Team
