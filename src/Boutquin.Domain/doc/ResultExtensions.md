# Class Name: ResultExtensions

**Namespace:** `Boutquin.Domain.Extensions`

Extension methods for matching, transforming and chaining [Result](Result.md) values.

| Method | Extends | On success | On failure |
|---|---|---|---|
| `Match` | `Result`, `Result<T>` | Returns `onSuccess(...)` | Returns `onFailure(error)` |
| `Map` | `Result<T>` | Wraps the projected value in a new result | Passes the error on |
| `Bind` | `Result<T>` | Returns the result of the next operation | Passes the error on |
| `Tap` | `Result<T>` | Runs an action, returns the same result | Returns the same result |
| `OnFailure` | `Result<T>` | Returns the same result | Runs an action, returns the same result |
| `MatchAsync` | `Task` or `ValueTask` of `Result` or `Result<T>` | Awaits `onSuccess(...)` | Awaits `onFailure(error)` |
| `BindAsync`, `TapAsync` | `Task` or `ValueTask` of `Result<T>` | As `Bind` and `Tap`, with async delegates | As `Bind` and `Tap` |

Every method throws `ArgumentNullException` for a null argument.

## Methods

### `T Match<T>(this Result result, Func<T> onSuccess, Func<Error, T> onFailure)`

Executes one of two functions based on the result's success or failure state.

**Type Parameters:**
- `T` — The return type of both functions.

**Parameters:**
- `result` (Result): The result to match against.
- `onSuccess` (Func&lt;T&gt;): Function to execute on success.
- `onFailure` (Func&lt;Error, T&gt;): Function to execute on failure, receiving the error.

**Returns:** The return value of whichever function was executed.

```csharp
var result = PerformOperation();
var message = result.Match(
    onSuccess: () => "Operation succeeded.",
    onFailure: error => $"Failed: {error.Description}");
```

### `TResult Match<TResult, TValue>(this Result<TValue> result, Func<TValue, TResult> onSuccess, Func<Error, TResult> onFailure)`

Executes one of two functions based on the result's success or failure state, with access to the result's value on success.

**Type Parameters:**
- `TResult` — The return type of both functions.
- `TValue` — The type of value carried by the result.

**Parameters:**
- `result` (Result&lt;TValue&gt;): The result to match against.
- `onSuccess` (Func&lt;TValue, TResult&gt;): Function to execute on success, receiving the value.
- `onFailure` (Func&lt;Error, TResult&gt;): Function to execute on failure, receiving the error.

**Returns:** The return value of whichever function was executed.

```csharp
var result = Divide(10, 2);
var message = result.Match(
    onSuccess: value => $"Result: {value}",
    onFailure: error => $"Error: {error.Description}");
```

### `Map`, `Bind`, `Tap` and `OnFailure`

`Map` transforms the value. `Bind` calls another operation that itself returns a `Result`, so failures
short-circuit. `Tap` and `OnFailure` run side effects such as logging and leave the result unchanged.
If a `Map` projection returns null, the outcome is a failure carrying `Error.NullValue`.

```csharp
Result<int> Parse(string text) =>
    int.TryParse(text, out var number) ? number : Error.BadRequest("Parse", "Not a number.");
Result<int> Half(int number) =>
    number % 2 == 0 ? number / 2 : Error.BadRequest("Half", "Not even.");

var message = Parse("42")
    .Bind(Half)
    .Map(number => $"Half is {number}")
    .Tap(text => Console.WriteLine(text))
    .OnFailure(error => Console.WriteLine(error.Code))
    .Match(text => text, error => error.Description); // "Half is 21"
```

### `MatchAsync`, `BindAsync` and `TapAsync`

These extend `Task<Result<T>>` and `ValueTask<Result<T>>`, take delegates that return a `Task`, and return
a `ValueTask`. `MatchAsync` also extends the same tasks of the non-generic `Result`.

```csharp
Task<Result<int>> LoadAsync() => Task.FromResult(Result.Success(42));

var text = await LoadAsync()
    .TapAsync(number => Console.Out.WriteLineAsync($"Loaded {number}"))
    .MatchAsync(
        number => Task.FromResult($"Loaded {number}"),
        error => Task.FromResult(error.Description));
```
