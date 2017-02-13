### Caching navigation pages
To save a navigation stack, all that is required is to cache the page with the navigation stack you wish to save.

For example, let's assume we have a ```MasterDetailPage``` as our ```MainPage```.

```csharp
public App() {
    NavigationService.SetMainPage(Nav.Get<MyMasterDetailPage>().Info());
}
```

And in the ```MyMasterDetailPage``` viewmodel we set the ```Detail``` to an instance of ```ProfilePage```. We want to navigate from within the ```ProfilePage``` page, so we'll request it as a ```NavigationPage```.

```csharp
public class MyMasterDetailPageViewModel
    : IMasterDetailPageProvider,
      IInitializeAware
{
    public IMasterDetailPageManager PageManager { get; set; }

    public void Initialize(IParametersService parameters)
    {
        PageManager.PresentPage(Nav.Get("ProfilePage").AsNavigationPage().Info());
    }

    public void PresentPage(NavigationInfo navigationInfo)
    {
        PageManager.PresentPage(navigationInfo);
    }
}
```

But this still doesn't save the navigation stack of the ```ProfilePage```. For that to happen, we need to create an auto-cache rule.

```csharp
registry.WhenPage<ProfilePage>().IsCreated().CachePage().AsLifetimeInstance("MyMasterDetailPage");
```

This rule will cache the ```ProfilePage``` instance we use to set the ```Detail``` of our ```MyMasterDetailPage```, and because we requested a NavigationPage, the navigation stack can be recovered from the cached page instance even if we switch to a different ```Detail``` page instance and return to our ```ProfilePage``` instance.