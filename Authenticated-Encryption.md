For [Authenticated Encryption](http://en.wikipedia.org/wiki/Authenticated_encryption), [Keyczar][] uses [Encrypt-Then-Mac](http://crypto.stackexchange.com/a/205) using [AES][] and [HMac-Sha1][]. The C# version additionally (and unofficially) offers an [AEAD][] [AES][] mode [GCM][].

### Standard Encrypt-Then-Mac


### Unofficial [AES][]-[GCM][]


[GCM]:http://en.wikipedia.org/wiki/GCM_mode
[AEAD]:http://en.wikipedia.org/wiki/AEAD_block_cipher_modes_of_operation
[AES]:http://en.wikipedia.org/wiki/Advanced_Encryption_Standard
[Keyczar]:http://keyczar.org
[HMAC-Sha1]:http://en.wikipedia.org/wiki/HMAC