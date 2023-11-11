# Shield MVVM - Bindable Properties
In MAUI, all bindings are done via the BindableProperty class. It isn't generic, so it can't be type-safe. It is also sealed. Thus, to create a type-safe/generic BindableProperty, the non-generic version is wrapped by the generic version. Extension methods are then created that force the type-safety via the Bind* methods, but they ultimately return the MAUI non-generic versions that are actually doing the full binding work. If developers create new controls or templates, they will also have to create these extension methods that return the generic version and wrap everything.

However, Microsoft ended up doing something very weird when it came to how the BindableProperties are hooked up via XAML property setters. It uses reflection to get the property's corresponding binding property by adding the word "Property" to the end of the property name and also only pulls in BindableProperties that are specifically BindableProperty type. Thus, the generically wrapped ones won't meet the reflection requirement and the XAML property calls won't actually work... Unless you cheat and have one bindable property for the generic call and then another one that isn't generic for the reflection to call correctly.  If you were creating a new control that wanted to expose some sort of specific property, the code would end up looking something like this:

```csharp
public static readonly BindableProperty<string> MyTextPropertyBind = new(BindableProperty.Create(
    nameof(MyText), 
    typeof(string), 
    typeof(MyControl), 
    propertyChanged: value => ...);

private static readonly BindableProperty MyTextProperty = MyTextPropertyBind.BindablePropertyValue;

public string MyText
{
    get => GetValue(MyTextPropertyBind);
    set => SetValue(MyTextProperty);
}
```

Oddly enough, the reflection code uses something with Xamarin where the BindableProperty shouldn't be private, but this still works fine for whateve reason. However, this should ensure the bindings work as expected. This is only an issue if the property is being set via XAML. If it is only done via BindingHelper, there actually isn't any issue.

That being said, to expose this new binding property to BindingHelper, a developer would also need to create a new extension method. That code would look like this:

```csharp
namespace CoreBTS.Maui.ShieldMVVM;

public static partial class ControlBindExtensionMethods
{
    public static Bindings.BindableProperty<string> BindMyText(this MyControl _) => MyControl.MyTextPropertyBind;
}
```

Then if a developer is working with MyControl in BindingHelper, they will see "BindMyText" property show up in the Intellisense.