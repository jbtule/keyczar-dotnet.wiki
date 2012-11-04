For [Digital Signatures](http://en.wikipedia.org/wiki/Digital_signature) [Keyczar] uses either [DSA][] or [RSA][].

You can use the KeyczarTool.exe to create an [DSA] signing key set by
```bat
KeyczarTool create --location=path_to_private_key_set --purpose=sign --assymetric
```
or an [RSA] signing keyset
```bat
KeyczarTool create --location=path_to_private_key_set --purpose=sign --assymetric=rsa
```
Then generate a primary private keyset
```bat
KeyczarTool addkey --location=path_to_private_key_set --status=primary
```
Then export a public keyset
```bat
KeyczarTool pubkey --location=path_to_private_key_set --destination=path_to_public_key_set
```



[Keyczar]:http://keyczar.org
[DSA]:http://en.wikipedia.org/wiki/Digital_Signature_Algorithm
[RSA]:http://en.wikipedia.org/wiki/RSA_(algorithm)