```csharp
public interface IMessagingService
{
    void Subscribe(string message, Action callback);

    void Subscribe<TArgs>(string message, Action<TArgs> callback);

    void SubscribeAsync(string message, Func<Task> callback);

    void SubscribeAsync<TArgs>(string message, Func<TArgs, Task> callback);

    void SendMessage(string message);

    void SendMessage<TArgs>(string message, TArgs args);

    void Unsubscribe(string message);

    void Unsubscribe<TArgs>(string message);
}
```