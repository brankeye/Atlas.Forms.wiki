### Navigating within a TabbedPage or CarouselPage

First, in the App class, we set the MainPage to a TabbedPage (or a CarouselPage, they both work the same way).

```csharp
public App()
{
    NavigationService.SetMainPage(Nav.Get<MyTabbedPage>().Info());
}
```

The TabbedPage code-behind.

```csharp
public partial class MyTabbedPage : TabbedPage
{
    public MyTabbedPage()
    {
        InitializeComponent();
        BindingContext = new MyTabbedPageViewModel();
    }
}
```

The MyTabbedPageViewModel will look like this.

```csharp
public class MyTabbedPageViewModel 
    : ITabbedPageProvider, 
      IInitializeAware
    {
        public IMultiPageManager PageManager { get; set; }

        public void Initialize(IParametersService parameters)
        {
            PageManager.AddPage(Nav.Get<FirstTabPage>().AsNavigationPage().Info());
            PageManager.AddPage(Nav.Get<SecondTabPage>().AsNavigationPage().Info());
            PageManager.AddPage(Nav.Get<ThirdTabPage>().Info());

            // Or set a template page
            // PageManager.SetPageTemplate(Nav.Get<TabTemplatePage>().Info());
        }

        public void PresentPage(int index) {
            PageManager.SetCurrentPage(index);
        }
    }
}
```