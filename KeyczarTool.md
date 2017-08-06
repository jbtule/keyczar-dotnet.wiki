### KeyczarTool

See also the [KeySetManage](KeySetManage) API for programatic access to these functions.

```
:> KeyczarTool.exe
No arguments specified.

Available commands are:

    create    - Create a new key set.
    addkey    - Add a new key to an existing key set.
    pubkey    - Extracts public keys to a new key set.
    promote   - Promote a given key version from the key set.
    demote    - Demote a given key version from the key set.
    revoke    - Revoke a given key version from the key set.
    importkey - Imports a key into to an existing key set.
    export    - Exports primary private key to a PKCS Pem file.
    usekey    - Uses keyset to encrypt or sign a message.
    password  - Adds, changes, or removes password from PBE keyset.
```

####create

```
:> KeyczarTool.exe create
Missing option: location, purpose

'create' - Create a new key set.

Expected usage: KeyczarTool.exe create <options>
<options> available:
  -l, --location=VALUE       The location of the key set.
  -o, --purpose=VALUE        The purpose of the key set (sign|crypt).
  -n, --name=VALUE           The key set name.
  -a, --asymmetric[=VALUE]   Use asymmetric algorithm (dsa|rsa).
  -u, --unofficial[=VALUE]   Use unofficial key type (aes_aead).
```

####addkey

```
:> KeyczarTool.exe addkey
Missing option: location, status

'addkey' - Add a new key to an existing key set.

Expected usage: KeyczarTool.exe addkey <options>
<options> available:
  -l, --location=VALUE       The location of the key set.
  -s, --status=VALUE         The status (active|primary).
  -b, --size=VALUE           The key size in bits.
  -c, --crypter=VALUE        The location of the crypter key set to crypt the
                               main key set.
  -p, --password             Password for crypting the key set or crypter key
                               set.
  -g, --padding=VALUE        RSA Padding (oaep|pkcs).
```

#### pubkey

```
:> KeyczarTool.exe pubkey
Missing option: destination, location

'pubkey' - Extracts public keys to a new key set.

Expected usage: KeyczarTool.exe pubkey <options>
<options> available:
  -l, --location=VALUE       The location of the key set.
  -d, --destination=VALUE    The destination location of the operation.
  -c, --crypter=VALUE        The location of the crypter key set to crypt the
                               main key set.
  -p, --password             Password for crypting the key set or crypter key
                               set.
```

#### promote

```
:> KeyczarTool.exe promote
Missing option: location, version

'promote' - Promote a given key version from the key set.

Expected usage: KeyczarTool.exe promote <options>
<options> available:
  -l, --location=VALUE       The location of the key set.
  -v, --version=VALUE        The key version.
```

#### demote

```
:> KeyczarTool.exe demote
Missing option: location, version

'demote' - Demote a given key version from the key set.

Expected usage: KeyczarTool.exe demote <options>
<options> available:
  -l, --location=VALUE       The location of the key set.
  -v, --version=VALUE        The key version.
```

#### revoke

```
:> KeyczarTool.exe revoke
Missing option: location, version

'revoke' - Revoke a given key version from the key set.

Expected usage: KeyczarTool.exe revoke <options>
<options> available:
  -l, --location=VALUE       The location of the key set.
  -v, --version=VALUE        The key version.
```

#### importkey

```
:> KeyczarTool.exe importkey
Missing option: importlocation, location, status

'importkey' - Imports a key into to an existing key set.

Expected usage: KeyczarTool.exe importkey <options>
<options> available:
  -l, --location=VALUE       The location of the key set.
  -i, --importlocation=VALUE The location of the import file.
  -s, --status=VALUE         The status (active|primary).
  -c, --crypter=VALUE        The location of the crypter key set to crypt the
                               main key set.
  -p, --password             Password for crypting the key set or crypter key
                               set.
```

#### export

```
:> KeyczarTool.exe export
Missing option: destination, location

'export' - Exports primary private key to a PKCS Pem file.

Expected usage: KeyczarTool.exe export <options>
<options> available:
  -l, --location=VALUE       The location of the key set.
  -d, --destination=VALUE    The destination location of the operation.
  -c, --crypter=VALUE        The location of the crypter key set to crypt the
                               main key set.
  -p, --password             Password for crypting the key set or crypter key
                               set.
```

#### usekey

```
:> KeyczarTool.exe usekey
Missing option: location, message

'usekey' - Uses keyset to encrypt or sign a message.

Expected usage: KeyczarTool.exe usekey <options> message [extra-parameters...]
<options> available:
  -l, --location=VALUE       The location of the key set.
      --location2=VALUE      The locatione of the 2nd key set.
      --format=VALUE         Output usage for key (crypt|sign|sign-
                               timeout|sign-vanilla|sign-attached|crypt-
                               session|crypt-signedsession).
  -d, --destination=VALUE    The destination location of the operation.
      --destination2=VALUE   The second destination location of the operation.
  -c, --crypter=VALUE        The location of the crypter key set to crypt the
                               main key set.
      --crypter2=VALUE       The location of the crypter key set to crypt the
                               2nd key set.
  -p, --password             Password for crypting the key set or crypter key
                               set.
      --password2            Password for crypting the 2nd key set or 2nd
                               crypter key set.
      --file                 The message is a file location.
      --binary               Use raw binary output.
      --compression[=VALUE]  Use Compression (zlib|gzip).
```

#### password

```
:> KeyczarTool.exe password
Missing option: location

'password' - Adds, changes, or removes password from PBE keyset.

Expected usage: KeyczarTool.exe password <options>
<options> available:
  -l, --location=VALUE       The location of the key set.
  -r, --remove               Remove password from the key set.
```