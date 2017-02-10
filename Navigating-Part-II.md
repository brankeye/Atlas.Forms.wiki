### Navigating within a MasterDetailPage

First, in the App class, we set the MainPage to a MasterDetailPage.

```csharp
public App()
{
    NavigationService.SetMainPage(Nav.Get<MyMasterDetailPage>().Info());
}
```

The MyMasterDetailPage code-behind will look like this.

```csharp
public partial class MyMasterDetailPage : MasterDetailPage
{
    public MyMasterDetailPageViewModel ViewModel => _vm ??
        (_vm = CurrentPage.BindingContext as MyMasterDetailPageViewModel);
    private MyMasterDetailPageViewModel _vm;

    public MainMasterDetailPage()
    {
        InitializeComponent();
        BindingContext = new MyMasterDetailPageViewModel();

            var masterPageItems = new List<MasterPageItem>
            {
                new MasterPageItem
                {
                    Title = "MyContentPage",
                    PageInfo = Nav.Get("MyContentPage").AsNavigationPage().Info()
                },
                new MasterPageItem
                {
                    Title = "MyTabbedPage",
                    PageInfo = Nav.Get("MyTabbedPage").Info()
                }
            };
            listView.ItemsSource = masterPageItems;

            listView.ItemSelected += ListView_OnItemSelected;
        }

    public IMasterDetailPageManager PageManager { get; set; }

    private void ListView_OnItemSelected(object sender, SelectedItemChangedEventArgs selectedItemChangedEventArgs)
    {
        var selectedItem = (MasterPageItem)selectedItemChangedEventArgs.SelectedItem;
        (BindingContext as ViewModels.Pages.MainMasterDetailPage)?.PresentPage(selectedItem.PageInfo);
        IsPresented = false;
    }
}
```csharp