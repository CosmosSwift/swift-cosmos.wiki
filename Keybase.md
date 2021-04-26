# Keybase

``` swift
public protocol Keybase 
```

## Requirements

### list()

``` swift
func list() throws -> [KeyInfo]
```

### get(name:​)

``` swift
func get(name: String) throws -> KeyInfo
```

### getByAddress(address:​)

``` swift
func getByAddress(address: AccountAddress) throws -> KeyInfo
```

### delete(name:​passphrase:​skipPass:​)

``` swift
func delete(name: String, passphrase: String, skipPass: Bool) throws
```

### sign(name:​passphrase:​message:​)

``` swift
func sign(name: String, passphrase: String, message: Data) throws -> (Data, PublicKeyProtocol)
```

### createMnemonic(name:​language:​password:​algorithm:​)

``` swift
func createMnemonic(
        name: String,
        language: Language,
        password: String,
        algorithm: SigningAlgorithm
    ) throws -> (info: KeyInfo, seed: String)
```

### createAccount(name:​mnemonic:​bip39Password:​encryptPassword:​hdPath:​algorithm:​)

``` swift
func createAccount(
        name: String,
        mnemonic: String,
        bip39Password: String,
        encryptPassword: String,
        hdPath: String,
        algorithm: SigningAlgorithm
    ) throws -> KeyInfo
```

### createLedger(name:​algorithm:​humanReadablePart:​account:​index:​)

``` swift
func createLedger(
        name: String,
        algorithm: SigningAlgorithm,
        humanReadablePart: String,
        account: UInt32,
        index: UInt32
    ) throws -> KeyInfo
```

### createOffline(name:​publicKey:​algorithm:​)

``` swift
func createOffline(
        name: String,
        publicKey: PublicKeyProtocol,
        algorithm: SigningAlgorithm
    ) throws -> KeyInfo
```

### createMulti(name:​publicKey:​)

``` swift
func createMulti(
        name: String,
        publicKey: PublicKeyProtocol
    ) throws -> KeyInfo
```

### update(name:​oldPassword:​getNewPassword:​)

``` swift
func update(
        name: String,
        oldPassword: String,
        getNewPassword: () throws -> String
    ) throws
```

### \`import\`(name:​armor:​)

``` swift
func `import`(name: String, armor: String) throws
```

### importPrivateKey(name:​armor:​passphrase:​)

``` swift
func importPrivateKey(
        name: String,
        armor: String,
        passphrase: String
    ) throws
```

### importPublicKey(name:​armor:​)

``` swift
func importPublicKey(
        name: String,
        armor: String
    ) throws
```

### export(name:​)

``` swift
func export(name: String) throws -> String
```

### exportPublicKey(name:​)

``` swift
func exportPublicKey(name: String) throws -> String
```

### exportPrivateKey(name:​decryptPassphrase:​encryptPassphrase:​)

``` swift
func exportPrivateKey(
        name: String,
        decryptPassphrase: String,
        encryptPassphrase: String
    ) throws -> String
```

### exportPrivateKeyObject(name:​passphrase:​)

``` swift
func exportPrivateKeyObject(
        name: String,
        passphrase: String
    ) throws -> PrivateKey
```

### supportedAlgorithms

``` swift
var supportedAlgorithms: [SigningAlgorithm] 
```

### supportedAlgorithmsLedger

``` swift
var supportedAlgorithmsLedger: [SigningAlgorithm] 
```

### closeDatabase()

``` swift
func closeDatabase()
```
