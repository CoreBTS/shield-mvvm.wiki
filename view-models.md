# Shield MVVM - View Models

Shield MVVM allows for View Model to View Model navigation by building on top of MAUI's built in navigation system. In order for everything to work, developers need to to use IPageViewModel (or IDialogViewModel to show Dialogs) interface to define all their View Models. However, there are PageViewModelBase classes that can be used instead in order to not have to implement everything from scratch.

For both Pages and Dialogs, there are three different classes that take different generic parameters depending on how a View Model is being navigated to.

## Common View Model Behavior
There is a common base class that all pages and dialogs inherit from named BaseViewModelBase. This, in turn, inherits from ObservableObject from the MVVM Community Toolkit. This gives developers access to helper methods that automatically raise property change events like SetProperty while also implementing the INotifyPropertyChang(ed/ing) interfaces. BaseViewModelBase has a few important behaviors to take advantage of.

### InitializeAsync
This method will always run exactly once while navigating (or popping up). The intent is to load as much data as possible here as the user would be seeing some sort of loading mechanism while the page/dialog is doing this longest setup call.

### OnViewCreated
This method will also only run exactly once while navigating (or popping up), but it will immediately run as soon as the View Model is tied directly to the page/dialog. There may not be much use for this sort of method, but it exists just in case.

### OnViewDestroying
This method will only run once after the page or dialog has been closed. Developers can use this method to tear down anything in the View Model.

### RaisePropertyChanged
This optional method simply calls MVVM Community Toolkit's OnPropertyChanged, but developers can override this as needed.

## Basic View Model
If no parameters need to be sent and no result needs to be returned, then the a developer should use PageViewModelBase (or DialogViewModelBase). This class takes no generic parameters

## Parameter View Model


## Result View Model