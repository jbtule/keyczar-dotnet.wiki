To manage key rotation/creation programmatically use a `MutableKeySet` to modify that key set and then save it.

```csharp
using(var mutKeySet = new MutableKeySet(keySet)){
	//do stuff
    //then save.
    var writer =new KeySetWriter("path_to_key_set", overwrite: true)
    mutKeySet.Save(writer);
}
```

**Actions available:**

Add a new randomly generated key.

```csharp
public int AddKey(KeyStatus status, int keySize =0, object options=null)
```

Add a prexisting key

```csharp
public int AddKey(KeyStatus status, Key key)
```

Promote a key version

```csharp
public KeyStatus Promote(int version)
```

Demote a key version

```csharp
public KeyStatus Demote(int version)
```

Revoke a key version

```csharp
public bool Revoke(int version)
```

Create a Public Key Set

```csharp
public MutableKeySet PublicKey()
```

**Available official Key Set Writers:**

Write out a plain old key set to disk.

```csharp
public KeySetWriter(string location, bool overwrite =false)
```

Encrypt a key set with an `Encrypter`.

```csharp
public EncryptedKeySetWriter(IKeySetWriter writer, Encrypter encrypter)
```
Encrypt a key set with an `Password`.

```csharp
PbeKeySetWriter(IKeySetWriter writer, Func<string> passwordPrompt, int iterationCount = 4096)
```
**Available [Unofficial API](UnofficialAPI) Key Set Writers:**

Write out a keyset in a single binary stream

```csharp
public BlobKeySetWriter(Stream writeStream)
```

