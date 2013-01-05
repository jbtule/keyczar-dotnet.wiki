For extra static error checking, Keyczar-dotnet has a `WebBase64` type that is used in the API when that encoding is expected in a string. 

The WebBase64 for convenience and interoperability will allow you to: 

 - *implicitly* cast to a string `string stringTypeWebBase64 = webBase64TypeVar;`
 - *explicitly* cast when you know it's the case of the underlying data `WebBase64 webBase64TypeVar = (WebBase64) stringTypeWebBase64;`.
 - For convenience you can call `byte[] rawBytes = webBase64TypeVar.ToBytes()` and `WebBase64.FromBytes(rawBytes)` when dealing with raw bytes.