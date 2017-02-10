```csharp
public interface IParametersService
{
    IDictionary<string, object> GetDictionary();

    bool TryAdd(string key, object item);

    // Uses name of the type as the key
    bool TryAdd(object item);

    T TryGet<T>(string key);

    // Uses name of the type as the key
    T TryGet<T>();

    bool TryRemove(string key);

    // Uses name of the type as the key
    bool TryRemove<T>();
}
```