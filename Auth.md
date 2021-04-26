# Auth

``` swift
public enum Auth 
```

## Methods

### `defaultTransactionDecoder(codec:)`

``` swift
public static func defaultTransactionDecoder(codec: Codec) -> TransactionDecoder 
```

### `defaultTransactionEncoder(codec:)`

``` swift
public static func defaultTransactionEncoder(codec: Codec) -> TransactionEncoder 
```

### `anteHandler(accountKeeper:supplyKeeper:signatureVerificationGasConsumer:)`

``` swift
public static func anteHandler(
        accountKeeper: AccountKeeper,
        supplyKeeper: SupplyKeeper,
        signatureVerificationGasConsumer: SignatureVerificationGasConsumer
    ) -> AnteHandler? 
```

### `defaultSignatureVerificationGasConsumer(gasMeter:signatue:publicKey:parameters:)`

``` swift
public static func defaultSignatureVerificationGasConsumer(
        gasMeter: GasMeter,
        signatue: Data,
        publicKey: PublicKeyProtocol,
        parameters: AuthParameters
    ) throws 
```
