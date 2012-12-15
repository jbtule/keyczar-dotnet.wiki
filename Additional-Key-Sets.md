##Keyset Design

There are two kinds of key sets, a base key set that describe where to get the key set data, or a transforming key set that will take a base key set's bytes and decode it to json.

##Standard Key Sets

### plain old KeySet : base key set
This is the standard key set format and is a directory of json files on disk.

```csharp
var keySet = new KeySet("path_to_keyset");
```

### EncryptedKeySet : transforming key set
Uses a Crypter with a separate key set to decrypt the keys of a base key set.

```csharp
using(var crypter= new Crypter("path_to_encrypting")){
    var encKeySet = new EncrytedKeySet(keySet, crypter);
    using(var otherCrypter = new Crypter(encKeySet)){
       //do stuff
    }
}
```
### PbeKeySet : transforming key set
Uses a passphrase to decrypt a base key set

## Unofficial Key Sets

### BlobKeySet : base key set
   This represents a key set in a single blob of data for convenience, it doesn't have to be made with the api if you make a plain old key set with the KeyTool.exe just zip it up and it should match a BlobKeySet.

### WebKeySet : base key set

  A WebKeySet is a read only key set that is in the same format as the standard keyset. It just uses a url instead of a file path. It is advisable that you should only use this for public key sets or encrypted key sets.