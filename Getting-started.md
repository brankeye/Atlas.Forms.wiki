### Using Atlas.Forms
In your App class, inherit from ```AtlasApplication``` instead of ```Application```.

```csharp
public class App : AtlasApplication {}
```

### Register pages for navigation
In your App class, override ```RegisterPagesForNavigation``` and register pages as needed.

```csharp
protected override void RegisterPagesForNavigation(IPageNavigationRegistry registry)
{
    registry.RegisterPage<NavigationPage>(); // Key used will be "NavigationPage"
    registry.RegisterPage<DashboardPage, DashboardPageViewModel>(); // Key used will be "DashboardPageViewModel"
    // registry.RegisterPage<CustomNavigationPage>("NavigationPage"); // If using a custom NavigationPage
}
```

Now set your MainPage using the NavigationService in the constructor.

```csharp
public App() {
    NavigationInfo dashboardPage = Nav.Get<DashboardPageViewModel>().AsNavigationPage().Info();
    NavigationService.SetMainPage(dashboardPage);
}
```