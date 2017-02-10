```csharp
public interface IParametersService
{
    IDictionary<string, object> GetDictionary();

    bool TryAdd(string key, object item);

    T TryGet<T>(string key);

    bool TryRemove(string key);
}
```