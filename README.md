# Option

A functional programming Option type for Dart and Flutter with pattern matching support.

## Features

- **Sealed Option Type**: `Option<T>` with `Some<T>` and `None<T>` variants
- **Pattern Matching**: Use Dart's switch expressions for clean, safe pattern matching
- **Type Safety**: Compile-time safety with exhaustive pattern matching
- **Null Safety**: Provides a type-safe alternative to nullable types

## Getting started

Add the package to your `pubspec.yaml`:

```yaml
dependencies:
  option: ^1.0.0
```

## Usage

### Basic Option Usage

```dart
import 'package:option/option.dart';

Option<int> findFirstEven(List<int> numbers) {
  for (final number in numbers) {
    if (number.isEven) {
      return Some(number);
    }
  }
  return None();
}

void main() {
  final numbers = [1, 3, 5, 8, 9];
  final result = findFirstEven(numbers);

  switch (result) {
    case Some(:final value):
      print('Found even number: $value'); // Found even number: 8
    case None():
      print('No even numbers found');
  }
}
```

### Pattern Matching with Switch Expressions

```dart
String describeOption(Option<int> option) => switch (option) {
  Some(:final value) => 'Value: $value',
  None() => 'No value',
};

void main() {
  final someValue = Some(42);
  final noValue = None<int>();

  print(describeOption(someValue)); // Value: 42
  print(describeOption(noValue));   // No value
}
```

### Safe Value Extraction

```dart
void processOption(Option<String> option) {
  switch (option) {
    case Some(:final value):
      // Safely use the value
      print('Processing: $value');
    case None():
      // Handle the absence of value
      print('No value to process');
  }
}
```

### Converting from Nullable Types

```dart
Option<int> fromNullable(int? value) => value != null ? Some(value) : None();

void main() {
  final someValue = fromNullable(42);
  final noValue = fromNullable(null);

  switch (someValue) {
    case Some(:final value): print('Value: $value');
    case None(): print('No value');
  }
}
```

## Additional information

This package provides a functional programming approach to optional values in Dart and Flutter applications. It's inspired by Rust's `Option` type and provides a type-safe way to handle presence and absence of values.

- **Repository**: https://github.com/p424p424/flutter_package_option
- **Issues**: Please file issues on the GitHub repository
- **Contributions**: Pull requests are welcome!