Some years ago, I created a library called [GenericServices.StatusGeneric](https://github.com/JonPSmith/GenericServices.StatusGeneric) that provides a small, but powerful status handler. Its main job is to define a standard interface, `IStatusGeneric`, to pass back the status of the a method etc. The key properties in the `IStatusGeneric` interface define the status are:

- `IReadOnlyList<ErrorGeneric> Errors`, which starts empty but there are methods to add a error to this list.
- `string Message`, which can optionally set a success message.
   - If there are errors then your success message is replaced with "Failed with NN errors".
- `bool IsValid`, which is `true` if there aren't any errors.
- `bool HasErrors`, which is `true` if there are any errors.
- There is also a `IStatusGeneric<out T>` version which returns a value:
   - If there are no errors it returns the value set by the `SetResult<T>` method
   - If there are errors, it returns `default<T>`


To add localization to the AuthP library, then I had to create a new version of 