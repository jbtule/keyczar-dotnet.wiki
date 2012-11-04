For [Message Authentication Code](http://en.wikipedia.org/wiki/Message_authentication_code) signing [Keyczar](http://keyczar.org) uses [HMAC-Sha1](http://en.wikipedia.org/wiki/HMAC).

Use the `Keyczar tool` to create an symmetric signing key set
```bat
KeyczarTool create --location=path_to_key_set --purpose=sign
```
then use the tool to create a primary signing key
```bat
KeyczarTool addkey --location=path_to_key_set --status=primary
```

In your project you can generate a signature
```csharp
            using (var signer = new Signer("path_to_keyset"))
            {
                return signer.Sign(plaintext);
            }
```
And verify it
```csharp
 using (var verifier = new Verifier("path_to_keyset"))
            {
                return verifier.Verify(plaintext, signature);
            }
```
See Also [Additional Signing Modes](Additional-Signing-Modes)