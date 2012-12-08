Because [Public Key Cryptography](http://en.wikipedia.org/wiki/Public-key_cryptography) is a slow and expensive and better suited to small amounts of data. Keyczar has a built in API that mixes asymmetric and symmetric encryption.  It requires an asymmetric key set as show in [Public/Private Encryption](Public-Private-Encryption) and uses that the public key to encrypt a random AES key and random HMAC key stored as `SessionMaterial` and then encrypts your plaintext with that AES key, so that if you provide that `SessionMaterial` with the private key you can decrypt the plaintext.

So for encryption and creating the session
```csharp
string sessionMaterial;
WebBase64 cipherText;
using(var encrypter = new Encrypter("path_to_public_key_set"))
using(var sessionCrypter = new SessionCrypter(encrypter))
{
  sessionMaterial =sessionCrypter.SessionMaterial;
  cipherText = sessionCrypter.Encrypt(plaintext);
}
```
Then to decrypt from a session
```csharp
using(var crypter = new Crypter("path_to_private_key_set"))
using(var sessionCrypter = new SessionCrypter(crypter, sessionMaterial))
{
   return sessionCrypter.Decrypt(cipherText);
}
```
note: If you are wondering what a [WebBase64](WebBase64) is, it's a static type for a web safe base64 encoded string.
### Unofficial

The C# api also has an alternative format for packing the symmetric key that makes the key type flexible.

So for encryption and creating the session
```csharp
string sessionMaterial;
string cipherText;
using(var encrypter = new Encrypter("path_to_public_key_set"))
using(var sessionCrypter = new SessionCrypter(encrypter, symmetricKeyType: KeyType.AES_AEAD, keyPacker: new BsonSessionKeyPacker()))
{
  sessionMaterial =sessionCrypter.SessionMaterial;
  cipherText = sessionCrypter.Encrypt(plaintext);
}
```
Then to decrypt from a session
```csharp
using(var crypter = new Crypter("path_to_private_key_set"))
using(var sessionCrypter = new SessionCrypter(crypter, sessionMaterial, keyPacker: new BsonSessionKeyPacker()))
{
   return sessionCrypter.Decrypt(cipherText);
}
```

