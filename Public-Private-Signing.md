For [Digital Signatures](http://en.wikipedia.org/wiki/Digital_signature) [Keyczar] uses either [DSA][] or [RSA][].

You can use the [KeyczarTool](KeyczarTool) to create an [DSA] signing key set by
```bat
:> KeyczarTool.exe create --location=path_to_private_key_set --purpose=sign --asymmetric
```
or an [RSA] signing key set
```bat
:> KeyczarTool.exe create --location=path_to_private_key_set --purpose=sign --asymmetric=rsa
```
Then generate a primary private key
```bat
:> KeyczarTool.exe addkey --location=path_to_private_key_set --status=primary
```
Then export a public keyset
```bat
:> KeyczarTool.exe pubkey --location=path_to_private_key_set --destination=path_to_public_key_set
```

In your project you can generate a signature
```csharp
using (var signer = new Signer("path_to_private_key_set"))
{
    return signer.Sign(plaintext);
}
```

And verify it
```csharp
using (var verifier = new Verifier("path_to_public_key_set"))
{
    return verifier.Verify(plaintext, signature);
}
```

See Also [Additional Signing Modes](Additional-Signing-Modes)


[Keyczar]:http://keyczar.org
[DSA]:http://en.wikipedia.org/wiki/Digital_Signature_Algorithm
[RSA]:http://en.wikipedia.org/wiki/RSA_(algorithm)