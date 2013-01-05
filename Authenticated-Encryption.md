For [Authenticated Encryption](http://en.wikipedia.org/wiki/Authenticated_encryption), [Keyczar][] uses [Encrypt-Then-Mac][] using [AES][] and [HMac-Sha1][]. The dotnet version additionally (and unofficially) offers an [AEAD][] [AES][] mode [GCM][].

### Standard Encrypt-Then-Mac

Use the [KeyczarTool](KeyczarTool) to create an symmetric crypt key set
```bat
:> KeyczarTool.exe create --location=path_to_key_set --purpose=crypt
```
then use the tool to create a primary crypt key
```bat
:> KeyczarTool.exe addkey --location=path_to_key_set --status=primary
```
In your project to encrypt,
```csharp
using(var encrypter = new Encrypter("path_to_key_set"))
{
     return encrypter.Encrypt(plaintext);
}
```
Then to decrypt,
```csharp
using(var crypter = new Crypter("path_to_key_set"))
{
     return crypter.Decrypt(ciphertext);
}
```


### [Unofficial API](UnofficialAPI): [AES][]-[GCM][]
The only difference to the standard mode is when using the [KeyczarTool](KeyczarTool) to create an symmetric crypt key set, pass the unofficial flag
```bat
:> KeyczarTool.exe create --location=path_to_key_set --purpose=crypt --unofficial
```


[GCM]:http://en.wikipedia.org/wiki/GCM_mode
[AEAD]:http://en.wikipedia.org/wiki/AEAD_block_cipher_modes_of_operation
[AES]:http://en.wikipedia.org/wiki/Advanced_Encryption_Standard
[Keyczar]:http://keyczar.org
[HMAC-Sha1]:http://en.wikipedia.org/wiki/HMAC
[Encrypt-Then-Mac]:http://crypto.stackexchange.com/a/205