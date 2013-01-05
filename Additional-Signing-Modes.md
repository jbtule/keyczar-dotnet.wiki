Besides `Signer` and `Verifier` for signing and verification there are some others for standard security patterns.

### TimeoutSigner/TimeoutVerifier
A TimeoutSigner will generate a signature with an expiration date and a TimeoutVerifier will verify only if the current time is before that expiration.

```csharp
using(var signer = new TimeoutSigner("path_to_private_key_set"){
 	return signer.Sign(input, new DateTime(2014,4,1));
}
```

### AttachedSigner/AttachedVerifier
An attached signer will add the signature to the data your are signing, and an AttachedVerifier will verify that data.

```csharp
WebBase64 signedMessage;
using (var signer = new AttachedSigner("path_to_private_key_set"))
 	signedMessage = signer.Sign(input);
}
```
*Note:* If you are wondering what a [WebBase64](WebBase64) is, it's a static type for a web safe base64 encoded string.

Then to get the verified message back

```csharp
string verifiedMessage;
using (var verifier = new AttachedVerifier("path_to_public_key_set"))
{
 	verifiedMessage = verifier.VerifiedMessage(input);
}
```
which will throw an `InvalidCryptoDataException` if the signature isn't valid, if you want to test it without throwing an exception when getting the verified message, then use `TryGetVerifiedMessage`

```csharp
string verifiedMessage;
bool verified;
using (var verifier = new AttachedVerifier("path_to_public_key_set"))
{
 	verified = verifier.TryGetVerifiedMessage(input, out verifiedMessage);
}
```

### VanillaSigner/VanillaVerifier
A VanillaSigner is just for signing data for better 3rd party compatibility, no headers or extra data is attached to the signature, a VanillaVerifier allows you to verify raw signatures.

*Note:* This is equivalent to the `UnversionedSigner/UnversionedVerifier` in the Java/C++/Python version of keyczar and compatible with most third party signing and verification that do an `RSA` or `DSA` `SHA1` digest signature.