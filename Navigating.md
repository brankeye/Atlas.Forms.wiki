In your App class, you'll need to register the ```NavigationPage```, the page you'll be navigating from, and the page you'll be navigating to.

```csharp
protected override void RegisterPagesForNavigation(IPageNavigationRegistry registry)
{
    registry.RegisterPage<NavigationPage>();
    registry.RegisterPage<MyPage, MyPageViewModel>();
    registry.RegisterPage<NextPage, NextPageViewModel>();
}
```

Then in the constructor set the MainPage.

```csharp
public class App : AtlasApplication
{
    public App() {
        var myPage = Nav.Get<MyPageViewModel>().AsNavigationPage().Info();
        NavigationService.SetMainPage(myPage);
    }
}
```

Now inherit from ```INavigationServiceProvider``` to gain access to a NavigationService instance that is unique to your ```MyPageViewModel``` class.

```csharp
public class MyPageViewModel : INavigationServiceProvider
{
    public INavigationService NavigationService { get; set; }

    public async Task Navigate() {
        var nextPage = Nav.Get<NextPageViewModel>().Info();
        await NavigationService.PushAsync(nextPage); // with optional parameters
    }
}
```

Then it is up to you to trigger the Navigate function however you'd like.
