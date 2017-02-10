### Navigating within a MasterDetailPage

First, in the App class, we set the MainPage to a MasterDetailPage.

```csharp
public App()
{
    NavigationService.SetMainPage(Nav.Get<MyMasterDetailPage>().Info());
}
```

Then the MyMasterDetailPage is as follows.

```XAML
<MasterDetailPage>
  <MasterDetailPage.Master>
    <ContentPage Title="Required">
      <StackLayout>
        <ListView x:Name="ListView">
          <ListView.ItemTemplate>
            <DataTemplate>
              <TextCell Text="{Binding Title}" Detail="{Binding Subtitle}" />
            </DataTemplate>
          </ListView.ItemTemplate>
        </ListView>
      </StackLayout>
    </ContentPage>
  </MasterDetailPage.Master>
</MasterDetailPage>
```

We'll need a model for the ListView DataTemplate to bind to.

```csharp
public class MasterPageItem
{
    public string Title { get; set; }

    public string Subtitle { get; set; }

    public NavigationInfo NavigationInfo { get; set; }
}
```

The MyMasterDetailPage code-behind will look like this.

```csharp
public partial class MyMasterDetailPage : MasterDetailPage
{
    private MyMasterDetailPageViewModel ViewModel => _vm ??
        (_vm = BindingContext as MyMasterDetailPageViewModel);
    private MyMasterDetailPageViewModel _vm;

    public MainMasterDetailPage()
    {
        InitializeComponent();
        BindingContext = new MyMasterDetailPageViewModel();

        var masterPageItems = new List<MasterPageItem>
        {
            new MasterPageItem
            {
                Title = "My profile",
                NavigationInfo = Nav.Get("MyProfilePage").AsNavigationPage().Info()
            },
            new MasterPageItem
            {
                Title = "My friends",
                NavigationInfo = Nav.Get("MyFriendsPage").Info()
            }
        };
        ListView.ItemsSource = masterPageItems;
        ListView.ItemSelected += ListView_OnItemSelected;
    }

    private void ListView_OnItemSelected(object sender, SelectedItemChangedEventArgs selectedItemChangedEventArgs)
    {
        var masterPageItem = (MasterPageItem) selectedItemChangedEventArgs.SelectedItem;
        ViewModel.PresentPage(masterPageItem.NavigationInfo);
        IsPresented = false;
    }
}
```

Next, we'll wire up the viewmodel to set the first Detail page, and implement the ```PresentPage``` method to allow us to switch Detail pages.

```csharp
public class MainMasterDetailPageViewModel 
    : IMasterDetailPageProvider, 
      IInitializeAware
{
    // The IMasterDetailPageProvider interface is required to inject the manager
    public IMasterDetailPageManager PageManager { get; set; }

    public void Initialize(IParametersService parameters)
    {
        PageManager.PresentPage(Nav.Get("MyProfilePage").AsNavigationPage().Info());
    }

    public void PresentPage(NavigationInfo navigationInfo)
    {
        PageManager.PresentPage(navigationInfo);
    }
}
```

There is some room for improvement here, such as moving the MasterPageItem list into the viewmodel to avoid duplicating NavigationInfo, but consider this a quick demonstration of how to setup a MasterDetailPage.