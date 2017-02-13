```csharp
public interface IPageCacheService
{
    IReadOnlyDictionary<string, CacheInfo> CachedPages { get; }

    Page GetCachedOrNewPage(NavigationInfo pageInfo, IParametersService parameters = null);

    Page GetNewPage(NavigationInfo pageInfo, IParametersService parameters = null);

    Page TryGetCachedPage(NavigationInfo pageInfo, IParametersService parameters = null);

    bool TryAddPage(NavigationInfo pageInfo, TargetPageInfo targetPageInfo);

    bool TryAddExistingPage(NavigationInfo pageInfo, Page page, TargetPageInfo targetPageInfo);

    bool RemovePage(NavigationInfo pageInfo);
}
```