# Shield MVVM - BindingHelper
BindingHelper is the main class a developer will interact with in the ContentPageBase<> and DialogPageBase<> classes. It is used to hook up all the bindings between the View Model and the View. It is setup in a way to allow chaining calls to make the code easier to read and maintain. Since the calls all have generic parameters, everything is forced to be type-safe, reducing bugs.

Both *PageBase<> classes create a new instance via the ViewModel that is injected and sets that instance to the "Binder" property. In some other cases, BindingHelper can be created directly and .Once and .For methods used - like creating template controls.

## Create
To make creating a new instance easier and not having to deal with the generic parameters, BindingHelper.Create(viewModel) should be used. The ViewModel being bound is a required parameter to create a BindingHelper.

## WithControl
To start, .WithControl(control) should be called that defines which control is being bound to. This will hookup the chaining in the next method calls.

## WithControls
Rarely, there may be some similar controls that call the same .For/.Once methods. Developers can send in all these controls in a single call and then all the chains calls will apply to all of the controls instead of just one at a time.

