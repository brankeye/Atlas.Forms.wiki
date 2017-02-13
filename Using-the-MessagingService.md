### Sending messages
Send messages with or without an argument.
```csharp
MessagingService.Current.SendMessage("RefreshData");
MessagingService.Current.SendMessage<IDictionary>("RefreshData", data);
```

### Subscribing to messages
Subscribe to messages with or without an argument, synchronously or asynchronously.
```csharp
MessagingService.Current.Subscribe("RefreshData", () =>
{
    RefreshData();
});

MessagingService.Current.Subscribe<IDictionary>("RefreshData", (data) =>
{
    RefreshData(data);
});

MessagingService.Current.SubscribeAsync<IDictionary>("RefreshData", async (data) =>
{
    await RefreshData(data); // returns a Task
});
```

### Unsubscribing from messages
Be sure to unsubscribe from messages after you are done with them.
```csharp
MessagingService.Current.Unsubscribe("RefreshData");
MessagingService.Current.Unsubscribe<IDictionary>("RefreshData"); // works for Subscribe/SubscribeAsync
```

### Replacing the MessagingService
Replace the MessagingService instance returned by ```MessagingService.Current``` by using the ```MessagingService.SetCurrent``` method.
```csharp
MessagingService.SetCurrent(() => new CustomMessagingService());
```