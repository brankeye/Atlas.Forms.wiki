Pass up to six arguments with the messaging service.

```csharp
public interface IMessagingService
{
void Subscribe(string message, Action callback);

        void Subscribe<T>(string message, Action<T> callback);

        void Subscribe<T1, T2, T3, T4, T5, T6>(string message, Action<T1, T2, T3, T4, T5, T6> callback);

        void SubscribeAsync(string message, Func<Task> callback);

        void SubscribeAsync<T>(string message, Func<T, Task> callback);

        void SubscribeAsync<T1, T2, T3, T4, T5, T6>(string message, Func<T1, T2, T3, T4, T5, T6, Task> callback);

        void SendMessage(string message);

        void SendMessage<T>(string message, T args);

        void SendMessage<T1, T2, T3, T4, T5, T6>(string message, T1 arg1, T2 arg2, T3 arg3, T4 arg4, T5 arg5, T6 arg6);

        void Unsubscribe(string message);

        void Unsubscribe<T>(string message);

        void Unsubscribe<T1, T2, T3, T4, T5, T6>(string message);
}
```