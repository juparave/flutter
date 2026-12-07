---
title: Riverpod patterns
parent: App architecture
---

# Flutter Riverpod 2025 Best Practices Guide

**Project**: TeloPromo
**Riverpod Version**: 3.1.0
**Generator Version**: 4.0.0
**Last Updated**: 2026-01-11

## Overview

This guide documents the latest Riverpod patterns for 2025, focusing on the breaking changes introduced in Riverpod 3.0 and best practices for code generation with `riverpod_generator` 4.0.

---

## 1. ProviderObserver API Changes (Riverpod 3.0)

### Breaking Change: New Method Signatures

Riverpod 3.0 introduced `ProviderObserverContext` to consolidate provider metadata and support the new mutations feature.

### Old API (Riverpod 2.x)
```dart
class MyObserver extends ProviderObserver {
  @override
  void didUpdateProvider(
    ProviderBase<Object?> provider,
    Object? previousValue,
    Object? newValue,
    ProviderContainer container,
  ) {
    // Access container directly
    final someProvider = container.read(myProvider);
  }
}
```

### New API (Riverpod 3.x)
```dart
// IMPORTANT: Must use 'final', 'base', or 'sealed' modifier
final class MyObserver extends ProviderObserver {
  @override
  void didUpdateProvider(
    ProviderObserverContext context,
    Object? previousValue,
    Object? newValue,
  ) {
    // Access container through context
    final someProvider = context.container.read(myProvider);

    // Access provider metadata
    final providerName = context.provider.name ?? context.provider.runtimeType;
  }
}
```

### Key Changes
1. **Class Modifier Required**: `ProviderObserver` is now a `base` class, so subclasses must be `final`, `base`, or `sealed`
2. **Unified Context Parameter**: Replaced `ProviderBase provider` and `ProviderContainer container` with single `ProviderObserverContext context`
3. **Context Properties**:
   - `context.container` - The ProviderContainer
   - `context.provider` - The provider that changed (equivalent to old `ProviderBase provider`)

### All ProviderObserver Methods

```dart
final class MyObserver extends ProviderObserver {
  @override
  void didAddProvider(
    ProviderObserverContext context,
    Object? value,
  ) {
    // Called when a provider initializes
  }

  @override
  void didUpdateProvider(
    ProviderObserverContext context,
    Object? previousValue,
    Object? newValue,
  ) {
    // Called when a provider emits a notification
  }

  @override
  void didDisposeProvider(
    ProviderObserverContext context,
  ) {
    // Called when a provider is disposed
  }
}
```

---

## 2. Error Logging Pattern (2025)

### Recommended Pattern: ProviderObserver for AsyncError

```dart
final class AsyncErrorLogger extends ProviderObserver {
  @override
  void didUpdateProvider(
    ProviderObserverContext context,
    Object? previousValue,
    Object? newValue,
  ) {
    final errorLogger = context.container.read(errorLoggerProvider);
    final error = _findError(newValue);

    if (error != null) {
      if (error.error is AppException) {
        errorLogger.logAppException(error.error as AppException);
      } else {
        errorLogger.logError(error.error, error.stackTrace);
      }
    }
  }

  AsyncError<dynamic>? _findError(Object? value) {
    if (value is AsyncError) {
      return value;
    }
    return null;
  }
}
```

### Registration in main.dart

```dart
void main() {
  final container = ProviderContainer(
    observers: [AsyncErrorLogger()],
  );

  runApp(UncontrolledProviderScope(
    container: container,
    child: const MyApp(),
  ));
}
```

### Pattern Matching for AsyncError (Modern Approach)

```dart
// Use switch expressions (Dart 3.0+) for clean AsyncError handling
Widget build(BuildContext context, WidgetRef ref) {
  final asyncValue = ref.watch(myProvider);

  return switch (asyncValue) {
    AsyncData(:final value) => Text('Data: $value'),
    AsyncError(:final error, :final stackTrace) => ErrorWidget(error),
    _ => const CircularProgressIndicator(),
  };
}
```

---

## 3. Code Generation Patterns (riverpod_generator 4.0)

### Setup

**pubspec.yaml**:
```yaml
dependencies:
  flutter_riverpod: ^3.1.0
  riverpod_annotation: ^4.0.0

dev_dependencies:
  riverpod_generator: ^4.0.0
  build_runner: ^2.10.4
  riverpod_lint: ^3.1.0
  custom_lint: ^0.8.1
```

### Basic Provider Pattern

```dart
import 'package:riverpod_annotation/riverpod_annotation.dart';

part 'my_provider.g.dart';

// Simple provider
@riverpod
String greeting(Ref ref) {
  return 'Hello, Riverpod 3.0!';
}

// Async provider (FutureProvider equivalent)
@riverpod
Future<User> currentUser(Ref ref) async {
  final repository = ref.watch(userRepositoryProvider);
  return repository.fetchCurrentUser();
}

// Stream provider
@riverpod
Stream<int> counter(Ref ref) async* {
  int count = 0;
  while (true) {
    await Future.delayed(const Duration(seconds: 1));
    yield count++;
  }
}
```

### Simplified Ref (No More Generics)

Riverpod 3.0 unified all ref types - no more `FutureProviderRef`, `StreamProviderRef`, etc.

```dart
// ✅ CORRECT (Riverpod 3.x)
@riverpod
Future<Data> fetchData(Ref ref) async {
  final api = ref.watch(apiProvider);
  return api.getData();
}

// ❌ OLD (Riverpod 2.x)
@riverpod
Future<Data> fetchData(FetchDataRef ref) async {
  // ...
}
```

### Family Providers

```dart
// Provider with parameters
@riverpod
Future<Product> product(Ref ref, String productId) async {
  final repository = ref.watch(productRepositoryProvider);
  return repository.fetchProduct(productId);
}

// Usage
final product = ref.watch(productProvider('product-123'));
```

### Class-Based Providers (AsyncNotifier)

```dart
@riverpod
class TodoList extends _$TodoList {
  @override
  Future<List<Todo>> build() async {
    // Initial load
    return _fetchTodos();
  }

  Future<void> addTodo(String title) async {
    state = const AsyncLoading();
    state = await AsyncValue.guard(() async {
      final newTodo = await _createTodo(title);
      final currentTodos = await future;
      return [...currentTodos, newTodo];
    });
  }

  Future<void> removeTodo(String id) async {
    state = const AsyncLoading();
    state = await AsyncValue.guard(() async {
      await _deleteTodo(id);
      final currentTodos = await future;
      return currentTodos.where((todo) => todo.id != id).toList();
    });
  }

  Future<List<Todo>> _fetchTodos() async {
    // Implementation
  }

  Future<Todo> _createTodo(String title) async {
    // Implementation
  }

  Future<void> _deleteTodo(String id) async {
    // Implementation
  }
}

// Usage
final todosAsync = ref.watch(todoListProvider);
ref.read(todoListProvider.notifier).addTodo('New task');
```

### Error Handling with AsyncValue.guard

```dart
@riverpod
class UserProfile extends _$UserProfile {
  @override
  Future<User> build(String userId) async {
    return _fetchUser(userId);
  }

  Future<void> updateName(String newName) async {
    // AsyncValue.guard automatically converts exceptions to AsyncError
    state = await AsyncValue.guard(() async {
      final user = await future;
      final updated = user.copyWith(name: newName);
      await _updateUser(updated);
      return updated;
    });
  }

  // Manual error handling (if you need custom logic)
  Future<void> updateEmail(String newEmail) async {
    try {
      state = const AsyncLoading();
      final user = await future;
      final updated = user.copyWith(email: newEmail);
      await _updateUser(updated);
      state = AsyncData(updated);
    } catch (error, stackTrace) {
      state = AsyncError(error, stackTrace);
      // Custom error handling logic
      rethrow;
    }
  }
}
```

### KeepAlive and AutoDispose

```dart
// Auto-dispose (default) - disposed when no longer watched
@riverpod
Future<Data> temporaryData(Ref ref) async {
  return fetchData();
}

// Keep alive - never disposed automatically
@Riverpod(keepAlive: true)
Future<Config> appConfig(Ref ref) async {
  return loadConfig();
}

// Manual keep-alive control
@riverpod
Future<Data> manualData(Ref ref) async {
  // Keep alive for 5 minutes after last listener
  final link = ref.keepAlive();
  Timer(const Duration(minutes: 5), link.close);

  return fetchData();
}
```

### Dependencies Between Providers

```dart
@riverpod
Future<User> currentUser(Ref ref) async {
  final authState = ref.watch(authStateProvider);
  if (authState.userId == null) {
    throw Exception('Not authenticated');
  }
  return fetchUser(authState.userId);
}

@riverpod
Future<List<Order>> userOrders(Ref ref) async {
  // This provider depends on currentUser
  // Will rebuild when currentUser changes
  final user = await ref.watch(currentUserProvider.future);
  return fetchOrders(user.id);
}
```

---

## 4. Provider Lifecycle Hooks

### onDispose Callback

```dart
@riverpod
Stream<Location> locationStream(Ref ref) {
  final controller = StreamController<Location>();

  final subscription = LocationService().listen((location) {
    controller.add(location);
  });

  // Clean up when provider is disposed
  ref.onDispose(() {
    subscription.cancel();
    controller.close();
  });

  return controller.stream;
}
```

### invalidateSelf

```dart
@riverpod
class Counter extends _$Counter {
  @override
  int build() {
    // Auto-refresh every 10 seconds
    final timer = Timer.periodic(const Duration(seconds: 10), (_) {
      ref.invalidateSelf();
    });

    ref.onDispose(timer.cancel);

    return 0;
  }

  void increment() {
    state++;
  }
}
```

---

## 5. Testing Patterns

### Overriding Providers in Tests

```dart
testWidgets('shows user data', (tester) async {
  await tester.pumpWidget(
    ProviderScope(
      overrides: [
        // Override with mock data
        currentUserProvider.overrideWith((_) async {
          return User(id: '1', name: 'Test User');
        }),
      ],
      child: const MyApp(),
    ),
  );

  expect(find.text('Test User'), findsOneWidget);
});
```

### Testing AsyncNotifier

```dart
test('addTodo updates state', () async {
  final container = ProviderContainer(
    overrides: [
      // Mock dependencies
    ],
  );

  // Initial state
  expect(
    container.read(todoListProvider),
    const AsyncLoading<List<Todo>>(),
  );

  // Wait for initial load
  await container.read(todoListProvider.future);

  // Perform action
  await container.read(todoListProvider.notifier).addTodo('New task');

  // Verify state
  final todos = await container.read(todoListProvider.future);
  expect(todos.length, 1);
  expect(todos.first.title, 'New task');

  container.dispose();
});
```

---

## 6. Common Gotchas and Solutions

### Gotcha: Mutable State in ProviderObserver

**Problem**: For mutable states (StateController, ChangeNotifier), `previousValue` and `newValue` reference the same object.

**Solution**: Make a copy if you need to compare:
```dart
@override
void didUpdateProvider(
  ProviderObserverContext context,
  Object? previousValue,
  Object? newValue,
) {
  // For immutable states (AsyncValue, immutable data classes) this works fine
  if (previousValue != newValue) {
    // Handle change
  }

  // For mutable states, you need custom comparison logic
  if (newValue is StateController<int>) {
    // Custom logic
  }
}
```

### Gotcha: Provider Not Found in ProviderScope

**Problem**: Accessing a provider before the ProviderScope is built.

**Solution**: Use `ProviderScope.containerOf(context)` carefully:
```dart
// ✅ CORRECT - Inside a widget tree with ProviderScope
final container = ProviderScope.containerOf(context);

// ❌ WRONG - Outside ProviderScope
final container = ProviderScope.containerOf(context); // Throws!
```

### Gotcha: AsyncValue.guard vs Manual try-catch

**Best Practice**: Use `AsyncValue.guard` for standard error handling:
```dart
// ✅ PREFERRED
state = await AsyncValue.guard(() async {
  return performOperation();
});

// ⚠️ USE ONLY IF YOU NEED CUSTOM ERROR LOGIC
try {
  state = const AsyncLoading();
  final result = await performOperation();
  state = AsyncData(result);
} catch (error, stackTrace) {
  state = AsyncError(error, stackTrace);
  // Custom error handling
}
```

---

## 7. Migration Checklist

When migrating from Riverpod 2.x to 3.x:

- [ ] Update dependencies to Riverpod 3.1+ and riverpod_generator 4.0+
- [ ] Add `final`, `base`, or `sealed` modifier to all ProviderObserver subclasses
- [ ] Update `didUpdateProvider` to use `ProviderObserverContext`
- [ ] Replace `ProviderBase provider, ProviderContainer container` with `ProviderObserverContext context`
- [ ] Access container via `context.container` instead of direct parameter
- [ ] Access provider via `context.provider` instead of direct parameter
- [ ] Remove generic type parameters from Ref (use plain `Ref` instead of `FutureProviderRef<T>`)
- [ ] Run `flutter pub run build_runner build --delete-conflicting-outputs` to regenerate code
- [ ] Test all ProviderObserver implementations
- [ ] Test error logging and AsyncError handling
- [ ] Update tests that mock providers

---

## 8. Resources

### Official Documentation
- [Riverpod 3.0 Migration Guide](https://riverpod.dev/docs/3.0_migration)
- [What's New in Riverpod 3.0](https://riverpod.dev/docs/whats_new)
- [ProviderObserver API](https://docs-v2.riverpod.dev/docs/concepts/provider_observer)
- [Riverpod Generator Guide](https://riverpod.dev/docs/introduction/getting_started)

### Community Resources
- [Flutter Riverpod 2.0 Ultimate Guide by Andrea Bizzotto](https://codewithandrea.com/articles/flutter-state-management-riverpod/)
- [How to Auto-Generate Providers](https://codewithandrea.com/articles/flutter-riverpod-generator/)
- [Error Handling Best Practices](https://tillitsdone.com/blogs/error-handling-in-riverpod-guide/)
- [Riverpod 3.0 Overview by Peak Chu](https://medium.com/@lee645521797/flutter-riverpod-3-0-released-a-major-redesign-of-the-state-management-framework-f7e31f19b179)

### Package Links
- [riverpod package on pub.dev](https://pub.dev/packages/riverpod)
- [riverpod_generator package on pub.dev](https://pub.dev/packages/riverpod_generator)
- [riverpod_annotation package on pub.dev](https://pub.dev/packages/riverpod_annotation)
- [riverpod_lint package on pub.dev](https://pub.dev/packages/riverpod_lint)

---

## 9. Project-Specific Notes

### TeloPromo Implementation

**Error Logging**: `/Users/pablito/workspace/go/TeloPromo/app/lib/src/exceptions/async_error_logger.dart`
- Migrated to Riverpod 3.x API on 2026-01-11
- Uses `final class` modifier as required
- Intercepts AsyncError states from all providers
- Integrates with Sentry via errorLoggerProvider

**Registration**: `/Users/pablito/workspace/go/TeloPromo/app/lib/main.dart`
```dart
final container = ProviderContainer(
  observers: [AsyncErrorLogger()],
);
```

**Dependencies**:
- flutter_riverpod: ^3.1.0
- riverpod: ^3.1.0
- riverpod_annotation: ^4.0.0
- riverpod_generator: ^4.0.0 (dev)
- riverpod_lint: ^3.1.0 (dev)

---

## 10. Code Generation Commands

```bash
# Watch mode (recommended during development)
flutter pub run build_runner watch --delete-conflicting-outputs

# One-time build
flutter pub run build_runner build --delete-conflicting-outputs

# Clean and rebuild
flutter pub run build_runner clean
flutter pub run build_runner build --delete-conflicting-outputs

# With custom lint
flutter analyze
dart run custom_lint
```

---

**Document Version**: 1.0.0
**Last Updated**: 2026-01-11
**Author**: Claude Code (Anthropic)
