# Assert

This module provides a robust assertion mechanism for both release and debug builds.

## Usage

Import the module in your code:

```cpp
import gse.assert;
```

### Asserting Conditions

Use `gse::assert` to verify runtime conditions. If the condition is false, a modal dialog appears with context (file, line, function, comment). For development, you can Abort, Retry (break into debugger), or Ignore.

```cpp
void my_function(int x) {
    gse::assert(x > 0, "x must be positive");
}
```

### Assertion Failure Message

When an assertion fails, the following information is shown:

```
[Assertion Failure]
File: <file path>
Line: <line number>
Function: <function name>
Comment: <formatted_string>
```

## API Reference

### `gse::assert`

```cpp
auto assert(
    bool condition,
    std::string_view formatted_string,
    const std::source_location& loc = std::source_location::current()
) -> void;
```

- `condition`: Boolean to check.
- `formatted_string`: Description/comment.
- `loc`: Source location (auto-filled).

### Internal Functions

- `assert_func_internal(std::string_view message) noexcept -> void;`  
  Used for development assertions (shows modal dialog).

- `assert_func_production(std::string_view message) noexcept -> void;`  
  Used for production assertions (shows dialog, always terminates).