Besides `Signer` and `Verifier` for signing and verification there are some others for standard security patterns.

### TimeoutSigner TimeoutVerifier
A TimeoutSigner will generate a signature with an expiration date and a TimeoutVerifier will verify only if the current time is before that expiration.

### AttachedSigner AttachedVerifier
An attached signer will add the signature to the data your are signing, and an AttachedVerifier will verify that data.

### VanillaSigner VanillaVerifier
A VanillaSigner is just for signing data for better 3rd party compatibility, no headers or extra data is attached to the signature, a VanillaVerifier allows you to verify raw signatures.