```csharp
public class MainPageViewModel
{
    private void DisplayAlert()
    {
        PageDialogService.Current.DisplayAlert("Internet connection failed", "Please try to reconnect", "Ok");
    }
	
    private void DisplayAlert()
    {
        PageDialogService.Current.DisplayAlert("Internet connection failed", "Please try to reconnect", "Ok");
    }
	
    private void DisplayOptionAlert()
    {
        PageDialogService.Current.DisplayAlert("Accept survey?", "It won't take long", "Ok", "Nope");
    }
	
    private void DisplayActionSheet()
    {
        PageDialogService.Current.DisplayActionSheet("Save photo", "Cancel", "Delete", "Photo Roll", "Email");
    }
}
```