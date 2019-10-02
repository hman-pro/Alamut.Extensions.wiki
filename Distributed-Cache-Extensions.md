## Distributed Cache Helpers and Extensions powered by [MessagePack](https://github.com/neuecc/MessagePack-CSharp)  

This library fills in the gaps of not-implemented methods of [IDistributed-Cache](https://github.com/aspnet/Extensions/blob/master/src/Caching/Abstractions/src/IDistributedCache.cs) in ASP.NET Core caching library.

[IDistributed-Cache](https://github.com/aspnet/Extensions/blob/master/src/Caching/Abstractions/src/IDistributedCache.cs) gets and sets arrays of the byte as a basic data structure and for converting all kinds of other data-types (to and from bytes) we use [MessagePack](https://github.com/neuecc/MessagePack-CSharp) (for object data-type) and [BitConverter](https://docs.microsoft.com/en-us/dotnet/api/system.bitconverter?view=netcore-2.2) (for primitive data-types).

> The extremely fast [MessagePack](http://msgpack.org/) serializer for C#. It is 10x faster than [MsgPack-Cli](https://github.com/msgpack/msgpack-cli) and outperforms other C# serializers. MessagePack for C# also ships with built-in support for LZ4 compression - a high-speed compression algorithm. Performance is important, particularly in applications like game development, distributed computing, microservice architecture, and caching.  

***

### Installation

You should install [Alamut.Extensions.Caching with NuGet](https://www.nuget.org/packages/Alamut.Extensions.Caching):

    Install-Package Alamut.Extensions.Caching
    
Or via the .NET Core command-line interface:

    dotnet add package Alamut.Extensions.Caching

Either commands, from Package Manager Console or .NET Core CLI, will download and install all required dependencies.

***

### Change Default Serializer 
By calling the `SerializerProvider.SetDefaultSerializer()` at the startup of your app you can change the default serializer.  
[more info](https://github.com/SorenZ/Alamut.Extensions/wiki/Serialization)

***


### [Distributed Cache Value Type Extensions](https://github.com/SorenZ/Alamut.Extensions/blob/master/src/Alamut.Extensions.Caching/Distributed/DistributedCacheValueTypeExtensions.cs)  

Provides extension methods to set and get primitive data-types (powered by [BitConverter](https://docs.microsoft.com/en-us/dotnet/api/system.bitconverter?view=netcore-2.2))  

**Support Types:**
* bool
* string
* char
* double
* short
* int
* long
* float
* ushort
* uint
* ulong 
* DateTime

**Samples:**
```csharp
// arrange 
var key = "foo-bool";
var expected = true;

// act
await _cache.SetAsync(key, expected, new DistributedCacheEntryOptions());
var actual = await _cache.GetBoolAsync(key);

// assert 
Assert.Equal(expected, actual);
```
[comprehensive samples](https://github.com/SorenZ/Alamut.Extensions/blob/master/test/Alamut.Extensions.Caching.Test/Distributed/DistributedCacheValueTypeExtensionsTest.cs)


***


### [Distributed Cache Object Type Extensions](https://github.com/SorenZ/Alamut.Extensions/blob/master/src/Alamut.Extensions.Caching/Distributed/DistributedCacheRefTypeExtensions.cs)  

Provides extension methods to set and get object data-type  
**Methods:**
* `void Set<T>`
* `T Get<T>`
* `Task SetAsync<T>`
* `Task<T> GetAsync<T>`
* `bool TryGet<T>`
* `Task<(bool exist, T returnValue)> TryGetAsync<T>`

**Samples:**

```csharp
// arrange
const string key = "RefType_ASync_Get_Set";
var expected = new RefTypeObject
{
    foo = 1,
    bar = "test", 
    Created = DateTime.UtcNow
};

await _cache.SetAsync(key, expected, new DistributedCacheEntryOptions());

// act
var actual = await _cache.GetAsync<RefTypeObject>(key);

// assert
Assert.Equal(expected, actual);
```  
[comprehensive samples](https://github.com/SorenZ/Alamut.Extensions/blob/master/test/Alamut.Extensions.Caching.Test/Distributed/DistributedCacheRefTypeExtensionsTest.cs)

### [Distributed Cache Helper Extensions](https://github.com/SorenZ/Alamut.Extensions/blob/master/src/Alamut.Extensions.Caching/Distributed/DistributedCacheHelperExtensions.cs)  
_The purpose of this Extension class is to make it easy to use Distributed-Caching in your codebase._

**Methods:**  
* `T GetOrCreate<T>(this IDistributedCache cache,
            string key,
            Func<T> factory,
            TimeSpan? slidingExpiration = null,
            TimeSpan? absoluteExpirationRelativeToNow = null,
            DateTimeOffset? absoluteExpiration = null)`
* `Task<T> GetOrCreateAsync<T>(this IDistributedCache cache,
            string key,
            Func<Task<T>> factory,
            TimeSpan? slidingExpiration = null,
            TimeSpan? absoluteExpirationRelativeToNow = null,
            DateTimeOffset? absoluteExpiration = null) `


**Samples:**

```csharp
// arrange
const string key = "GetOrCreateAsync_Test";
var expected = new RefTypeObject
{
    foo = 1,
    bar = "test", 
    Created = DateTime.UtcNow
};

Func<Task<RefTypeObject>> factory = () =>
{
    return Task.FromResult(expected);
};

// act
var cacheResult = await _cache.GetOrCreateAsync(key, factory);

// assert
Assert.Equal(expected, cacheResult);
Assert.Equal(expected, _cache.Get<RefTypeObject>(key));
```  

[comprehensive samples](https://github.com/SorenZ/Alamut.Extensions/blob/master/test/Alamut.Extensions.Caching.Test/Distributed/DistributedCacheRefTypeExtensionsTest.cs)


***