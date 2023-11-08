# Shield MVVM - Navigation

INavigationService allows developers to navigate between pages or show dialogs. There are three main methods that can be called: NavigateToAsync, NavigateBackAsync, and ShowDialogPopupAsync.

## NavigateToAsync

There are three different versions of NavigateToAsync that take different generic parameters. The first one only takes the ViewModel to navigate to. If the ViewModel doesn't return anything and needs no input setup, this is the one to call. The code would look like this:

```csharp
await NavigationService.NavigateToAsync<SomeOtherViewModel>();
```

The second example takes a generic parameter where specific data can be passed in to setup the new ViewModel. The code would look like this:

```csharp
await NavigationService.NavigateToAsync<SomeOtherViewModel, SomeOtherArgs>(new SomeOtherArgs(Counter));
```

The last example takes generic parameters for the parameter data and the result being returned. The code would look like this:

```csharp
var result = await NavigationService.NavigateToAsync<SomeOtherViewModel, SomeOtherArgs, SomeResult>(new SomeOtherArgs(Counter));
SomeValue = result.SomeValue;
```
This third example will wait until the NavigateBackAsync method is called on the SomeOtherViewModel class before continuing, allowing the result to be used inline. 

Since there are no constraints on neither the Parameter nor the Result, there isn't a good way to Navigate to a View Model that returns a result but needs no parameter. In this instance, please use the "EmptyArgs" class provided in order to fulfill all the generic parameters.
```csharp
var result = await NavigationService.NavigateToAsync<SomeOtherViewModel, EmptyArgs, SomeResult>(EmptyArgs.Create());
SomeValue = result.SomeValue;
```

When a ViewModel is defined, the developer must use the appropriate base class that forces these generics. This will use a specific interface for that ViewModel, which will ensure calling only the correct version or else the code will not compile (type-safe). For each case, this is what SomeOtherViewModel's base class inheritance would look like:

First example:
```csharp
public class SomeOtherViewModel : PageViewModelBase {...}
```

Second example:
```csharp
public class SomeOtherViewModel : PageViewModelBase<SomeOtherArgs> {...}
```

Third example:
```csharp
public class SomeOtherViewModel : PageViewModelBase<SomeOtherArgs, SomeOtherResult> {...}
```
## NavigateBackAsync

When a ViewModel is finished with its work, NavigateBackAsync should be called. Each ViewModel has a helper method named "GoBackAsync" in order to standardize parameters more easily. The basic version and the parameter version only take a CancellationToken while the Result version requires the result to be sent back.  The code for each would look like this:

First/Second example:
```csharp
await GoBackAsync(token);
```

Third example:
```csharp
await GoBackAsync(new SomeOtherResult(Counter), token);
```

## ShowDialogPopupAsync

Similar to NavigateToAsync, ShowDialogPopupAsync has three different methods that take different generic parameters. The first one only takes the ViewModel to popup. If the ViewModel doesn't return anything and needs no input setup, this is the one to call. The code would look like this:

```csharp
await NavigationService.ShowDialogPopupAsync<SomeOtherDialogViewModel>();
```

The second example takes a generic parameter where specific data can be passed in to setup the new ViewModel. The code would look like this:

```csharp
await NavigationService.ShowDialogPopupAsync<SomeOtherDialogViewModel, SomeOtherDialogArgs>(new SomeOtherDialogArgs(Counter));
```

The last example takes generic parameters for the parameter data and the result being returned. The code would look like this:

```csharp
var result = await NavigationService.ShowDialogPopupAsync<SomeOtherDialogViewModel, SomeOtherDialogArgs, SomeDialogResult>(new SomeOtherDialogArgs(Counter));
SomeValue = result.SomeValue;
```
This third example will wait until the Popup is closed before continuing, allowing the result to be used inline.

Since there are no constraints on neither the Parameter nor the Result, there isn't a good way to Navigate to a View Model that returns a result but needs no parameter. In this instance, please use the "EmptyArgs" class provided in order to fulfill all the generic parameters.
```csharp
var result = await NavigationService.ShowDialogPopupAsync<SomeOtherDialogViewModel, EmptyArgs, SomeOtherDialogArgs>(EmptyArgs.Create());
SomeValue = result.SomeValue;
```

When a ViewModel is defined, the developer must use the appropriate base class that forces these generics. This will use a specific interface for that ViewModel, which will ensure calling only the correct version or else the code will not compile (type-safe). For each case, this is what SomeOtherDialogViewModel's base class inheritance would look like:

First example:
```csharp
public class SomeOtherDialogViewModel: DialogViewModelBase {...}
```

Second example:
```csharp
public class SomeOtherDialogViewModel: DialogViewModelBase<SomeOtherDialogArgs> {...}
```

Third example:
```csharp
public class SomeOtherDialogViewModel: DialogViewModelBase<SomeOtherDialogArgs, SomeOtherDialogResult> {...}
```

Each DialogViewModelBase has a built in CloseCommand that should be used to ultimately close the dialog and return control back to the caller. If the dialog returns a result, then you simply have to implement the GetResultAsync method that the CloseCommand will automatically call to return the result.