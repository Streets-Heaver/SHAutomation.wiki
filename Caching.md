## Caching
Caching allows you to find elements extremely quickly if you have found that element previously. Caches can be saved locally or to a Redis instance so even if an element has been found before on a previous day or a different machine it can still be found without any tree traversal. By saving a cache you can retrieve it before calling ```Find``` and avoid any visual tree traversal resulting in very quick UI interaction. If you are using SHAutomation on one machine then saving the cache locally will probably be fine however if you have multiple machines using SHAutomation with the same application (such as virtual machines running automated UI tests) then using Redis to store caches is recommended.

### How it works
When an element is found using the ```Find``` method the XPath to that element is stored. XPaths points to the exact location of that element within the applications visual tree and with the XPath we can avoid traversing the visual tree (a very slow operation) and retrieve the UI element directly. Cached XPaths can be saved either locally to ```AppData``` or to a Redis instance so subsequent finds can use the previously cached XPaths for lookup. Without any configuration ```Find``` will add to a temporary cache and retrieve elements using their previously cached XPath however these are not persisted between test runs, the real strength is saving the cache for use by test runs in the future.

#### Basic Cache Retrieval
Subsequent calls to ```Find``` using the same Automation Id/Condition will pull from the temporary cache.
```csharp
using var application = Application.Launch("C:\\ApplicationPath\\Application.exe");
using var automation = new UIA3Automation();
{
    var window = application.GetMainWindow(automation);
    var element = window.Find("elementAutomationId");
    //element2 will be found using the cached XPath stored when finding element
    var element2 = window.Find("elementAutomationId");
}
```

#### Local Cache File
To use a local cache file simply call ```GetXPathCache``` and pass in a cache key (the cache key will be used to retrieve the cache in the future). Once you are finished with the cache call ```SaveXPathCache``` with the same cache key. If you are using SHAutomation to write automated UI tests we recommend using the test name as the cache key. Once ```SaveXPathCache``` is called the cache will be serialised to JSON and store in ```AppData\Roaming\SHAutomation```.
```csharp
using var application = Application.Launch("C:\\ApplicationPath\\Application.exe");
using var automation = new UIA3Automation();
{
    var window = application.GetMainWindow(automation);
    window.GetXPathCache("CacheKey");

    var element = window.Find("elementAutomationId");
    var element2 = window.Find("elementAutomationId");

    window.SaveXPathCache("CacheKey");
}
```
#### Redis Cache
Instead of saving caches locally SHAutomation supports sending the cache to a Redis instance. This can be useful if you want multiple machines to share the cache. Using a Redis cache can result in huge performance gains if you are running automated UI tests using virtual machines, this is the configuration we use with SHAutomation internally.
##### Configuration
To configure SHAutomation to use a Redis cache you must first point it to a configuration file which outlines how to connect to your Redis instance, this is done using a json file which uses the following structure.
```json
{
  "RedisEndpoint" : "yourrediscache.redis.cache.windows.net",
  "RedisPassword" : "passwordtoyourredisinstance",
  "RedisPort" : 6380,
  "RedisUseSSL" : true
}
```
Once you have a json file with the configuration you need to pass this to ```GetMainWindow```.
```csharp
using var application = Application.Launch("C:\\ApplicationPath\\Application.exe");
using var automation = new UIA3Automation();
{
    var window = application.GetMainWindow(automation,"C:\\SHAutomation.json");
    window.GetXPathCache("CacheKey");

    var element = window.Find("elementAutomationId");
    var element2 = window.Find("elementAutomationId");

    window.SaveXPathCache("CacheKey");
}
```
Now when ```SaveXPathCache``` is called the cache will be serialised to JSON and stored in Redis with the key as the specified key value.