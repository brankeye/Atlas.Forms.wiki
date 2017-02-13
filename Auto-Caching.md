### Auto-cache rules
Important: When navigating, a cached instance of the page will be used automatically if it exists in the page cache. If no page exists in the cache, a new one will be created. This is handled automatically for you. To bypass this, request a page "AsNewInstance" when navigating using the "Nav" helper.

Before you begin making page-cache rules, you'll need to understand the underlying behavior behind them.

There are two triggers that control when pages are automatically cached.

* Appears - When page X appears, cache page Y.
* IsCreated - When page X is created, cache page Y.

There are four options for how page lifetime is handled if automatically cached.

* Default - Removed from cache after first retrieval (means same instance is never used twice).
* KeepAlive - Removed from cache when navigating forward or backward.
* LifetimeInstance - Removes page X when page Y is popped off the Navigation stack.
* SingleInstance - Never removed from cache. Yours to manage.

That's all. Now for making the rules.

### Register page types

Let's assume we have a MasterDetailPage as our MainPage, and we want to cache the Detail pages upon creation. This way, for each Detail page only one instance will be created and used throughout the lifetime of the app.

In your App class, we'll override ```RegisterPagesForNavigation``` and register our pages.

```csharp
protected override void RegisterPagesForNavigation(IPageNavigationRegistry registry)
{
    registry.RegisterPage<MyMasterDetailPage>(); // Key used will be "MyMasterDetailPage"
    registry.RegisterPage<ProfilePage>();
    registry.RegisterPage<FriendsPage>();
    registry.RegisterPage<SettingsPage>();
}
```

### Register auto-cache rules

In your App class override the ```RegisterPagesForCaching``` function.

```csharp
protected override void RegisterPagesForNavigation(IPageNavigationRegistry registry) 
{
    // when the page is created, it will be saved to the cache, and removed only when the "MyMasterDetailPage" instance is
    // navigated away from (i.e., popped from stack, MainPage changed).
    registry.WhenPage("ProfilePage").IsCreated().CachePage().AsLifetimeInstance("MyMasterDetailPage");
    registry.WhenPage("FriendsPage").IsCreated().CachePage().AsLifetimeInstance("MyMasterDetailPage");
}
```

That's all. In most cases it will not be necessary to automatically cache a page, such as with the example SettingsPage. If a page is not accessed frequently don't bother making a cache rule for it.

### Some more examples

```csharp
protected override void RegisterPagesForNavigation(IPageNavigationRegistry registry) 
{
    // When the profile page appears, save it to the cache as default instance.
    // It will be removed from the cache after first access.
    registry.WhenPage("ProfilePage").Appears().CachePage();

    // When the profile page appears, save it to the cache.
    // It will only be removed when we navigate forward or back.
    registry.WhenPage("ProfilePage").Appears().CachePage().AsKeepAlive();

    // When the friends page is created, save it to the cache.
    // Never removed from cache.
    registry.WhenPage("FriendsPage").IsCreated().CachePage().AsSingleInstance();
}
```