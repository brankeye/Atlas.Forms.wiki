### Navigating within a MasterDetailPage

First, in the App class, we set the MainPage to a MasterDetailPage.

```csharp
public App()
{
    NavigationService.SetMainPage(Nav.Get<MyMasterDetailPage>().Info());
}
```

The MyMasterDetailPage will be setup as follows.

```csharp
<MasterDetailPage>
  <MasterDetailPage.Master>
    <ContentPage Title="Required">
      <StackLayout>
        <ListView x:Name="ListView" VerticalOptions="FillAndExpand" SeparatorVisibility="None">
          <ListView.ItemTemplate>
            <DataTemplate>
              <TextCell Text="{Binding Title}" />
            </DataTemplate>
          </ListView.ItemTemplate>
        </ListView>
      </StackLayout>
    </ContentPage>
  </MasterDetailPage.Master>
</MasterDetailPage>
```

The MyMasterDetailPage code-behind will look like this.

```csharp
public partial class MyMasterDetailPage : MasterDetailPage
{
    private MyMasterDetailPageViewModel ViewModel => _vm ??
        (_vm = BindingContext as MyMasterDetailPageViewModel);
    private MyMasterDetailPageViewModel _vm;

    public IMasterDetailPageManager PageManager { get; set; }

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

    private void ListView_OnItemSelected(object sender, SelectedItemChangedEventArgs selectedItemChangedEventArgs)
    {
        var selectedItem = (MasterPageItem)selectedItemChangedEventArgs.SelectedItem;
        (BindingContext as ViewModels.Pages.MainMasterDetailPage)?.PresentPage(selectedItem.PageInfo);
        IsPresented = false;
    }
}
```csharp