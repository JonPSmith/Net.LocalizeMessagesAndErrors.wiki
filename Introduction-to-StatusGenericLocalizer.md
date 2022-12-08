Some years ago, I created a library called [`GenericServices.StatusGeneric`](https://github.com/JonPSmith/GenericServices.StatusGeneric) that provides a small, but powerful status handler. Its main job is to define a standard interface, `IStatusGeneric`, to pass back the status of the a method etc. The key properties in the `IStatusGeneric` interface define the status are:

- `IReadOnlyList<ErrorGeneric> Errors`, which starts empty, but there are methods to add a error to this list.
- `string Message`, which can optionally set a success message.
   - If there are errors then your success message is replaced with "Failed with NN errors".
- `bool IsValid`, which is `true` if there aren't any errors.
- `bool HasErrors`, which is `true` if there are any errors.
- There is also a `IStatusGeneric<out T>` version which returns a value:
   - If there are no errors it returns the value set by the `SetResult<T>` method
   - If there are errors, it returns `default<T>`

I used the `GenericServices.StatusGeneric` to build the large library called [AuthPermissions.AspNetCore](https://github.com/JonPSmith/AuthPermissions.AspNetCore) (shortened to AuthP) and it has hundreds of methods that return the  `IStatusGeneric` / `IStatusGeneric<T>` status. A user of the AuthP library wanted support for multiple languages (known as _localization_), which means I had to create a version of the `GenericServices.StatusGeneric` that handles localization. The solution is 

To add localization to the AuthP library, then I had to create a new version of the original status library, but can localize the `Errors` strings and the `Message`. It also hides the localization inside and still returns `IStatusGeneric` / `IStatusGeneric<T>` result. That stops me from having to change the other code that expects that interface.