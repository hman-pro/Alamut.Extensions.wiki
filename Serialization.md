## Serialization provides a global default serializer for the Alamut tool-set through [SerializerProvider](https://github.com/SorenZ/Alamut.Extensions/blob/master/src/Alamut.Extensions.Serialization/SerializerProvider.cs)  

#### How to set default Serializer (optional)
By calling the `SerializerProvider.SetDefaultSerializer()` at the startup of the app you can set the default serilizer.   
_The current default Serializer is [MessagePack](https://github.com/neuecc/MessagePack-CSharp)_

### Providers  
* [MessagePack](https://github.com/neuecc/MessagePack-CSharp)
* [Newtonsoft.Json](https://github.com/JamesNK/Newtonsoft.Json)

### Custom Provider  
If you want to use your own Serializer, Implement [ISerializer](https://github.com/SorenZ/Alamut.Extensions/blob/master/src/Alamut.Extensions.Serialization/ISerializer.cs) and set it by calling `SerializerProvider.SetDefaultSerializer()` method.

