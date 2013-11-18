For [Public Key Cryptography](http://en.wikipedia.org/wiki/Public-key_cryptography), [Keyczar][] uses [RSA][]. 

But for more general safer usage, see [Session Encryption](Session-Encryption)

Use the [KeyczarTool](KeyczarTool) to create an asymmetric crypt key set
```bat
:> KeyczarTool.exe create --location=path_to_private_key_set --purpose=crypt --asymmetric
```
Then generate a primary private key
```bat
:> KeyczarTool.exe addkey --location=path_to_private_key_set --status=primary
```
Then export a public keyset
```bat
:> KeyczarTool.exe pubkey --location=path_to_private_key_set --destination=path_to_public_key_set
```

In your project to encrypt,
```csharp
using(var encrypter = new Encrypter("path_to_public_key_set"))
{
     return encrypter.Encrypt(plaintext);
}
```
Then to decrypt,
```csharp
using(var crypter = new Crypter("path_to_private_key_set"))
{
     return crypter.Decrypt(ciphertext);
}
```



[Keyczar]:http://keyczar.org
[RSA]:http://en.wikipedia.org/wiki/RSA_(algorithm)