## ASP.NET Core Session Helpers and Extensions powered by [MessagePack](https://github.com/neuecc/MessagePack-CSharp)  

This library fills in the gaps of not-implemented methods of [ISession](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.http.isession) in ASP.NET Core.

[ISession](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.http.isession) gets and sets arrays of the byte as a basic data structure and for converting all kinds of other data-types (to and from bytes) we use [MessagePack](https://github.com/neuecc/MessagePack-CSharp) (for object data-type) and [BitConverter](https://docs.microsoft.com/en-us/dotnet/api/system.bitconverter?view=netcore-2.2) (for primitive data-types).

> The extremely fast [MessagePack](http://msgpack.org/) serializer for C#. It is 10x faster than [MsgPack-Cli](https://github.com/msgpack/msgpack-cli) and outperforms other C# serializers. MessagePack for C# also ships with built-in support for LZ4 compression - an extremely fast compression algorithm. Performance is important, particularly in applications like game development, distributed computing, microservice architecture, and caching.  

***

### Installation

You should install [Alamut.Extensions.Session with NuGet](https://www.nuget.org/packages/Alamut.Extensions.Session):

    Install-Package Alamut.Extensions.Session
    
Or via the .NET Core command-line interface:

    dotnet add package Alamut.Extensions.Session

Either commands, from Package Manager Console or .NET Core CLI, will download and install all required dependencies.

***

### Change Default Serializer 
By calling the `SerializerProvider.SetDefaultSerializer()` at the startup of your app you can change the default serializer.  
[more info](https://github.com/SorenZ/Alamut.Extensions/wiki/Serialization)

***

### [Session Value Type Extensions](https://github.com/SorenZ/Alamut.Extensions/blob/master/src/Alamut.Extensions.Session/SessionValueTypeExtensions.cs)  

Provides extension methods to set and get primitive data-types (powered by [BitConverter](https://docs.microsoft.com/en-us/dotnet/api/system.bitconverter?view=netcore-2.2))  

**Support Types:**
* bool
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
_session.Set(key, expected);
var actual = _session.GetBool(key);

// assert 
Assert.Equal(expected, actual);
```
[comprehensive samples](https://github.com/SorenZ/Alamut.Extensions/blob/master/test/Alamut.Extensions.Session.Test/AspNetValueTypeSessionExtensionsTests.cs)


***


### [Session Object Type Extensions](https://github.com/SorenZ/Alamut.Extensions/blob/master/src/Alamut.Extensions.Session/SessionRefTypeExtensions.cs)  

Provides extension methods to set and get object data-type  
**Methods:**
* `void Set<T>(this ISession session, string key, T value)`
* `T Get<T>(this ISession session, string key)`
* `bool TryGetValue<T>(this ISession session, string key, out T value)`

**Samples:**

```csharp
//Given
const string key = "tryGetValue-test";
var expected = new RefTypeObject
{
    foo = 1,
    bar = "test",
    Created = DateTime.UtcNow
};
_session.Set(key, expected);

//When
var result = _session.TryGetValue<RefTypeObject>(key, out var actual);

//Then
Assert.Equal(expected, actual);
```  
[comprehensive samples](https://github.com/SorenZ/Alamut.Extensions/blob/master/test/Alamut.Extensions.Session.Test/AspNetRefTypeSessionExtensionsTest.cs)