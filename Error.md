# Error

``` swift
public enum Error: Swift.Error 
```

## Inheritance

`Swift.Error`

## Enumeration Cases

### `invalidAddress`

``` swift
case invalidAddress(address: String)
```

### `unknownRequest`

``` swift
case unknownRequest(reason: String)
```

### `unauthorized`

``` swift
case unauthorized(reason: String)
```

### `jsonMarshal`

``` swift
case jsonMarshal(error: Swift.Error)
```

### `jsonUnmarshal`

``` swift
case jsonUnmarshal(error: Swift.Error)
```

### `decodingError`

``` swift
case decodingError(reason: String)
```

### `insufficientFunds`

``` swift
case insufficientFunds(reason: String)
```

### `invalidDenomination`

``` swift
case invalidDenomination(denomination: String)
```

### `keyNotFound`

``` swift
case keyNotFound(key: String)
```

### `invalidGenesis`

``` swift
case invalidGenesis(reason: String)
```

### `transactionDecode`

``` swift
case transactionDecode(reason: String)
```

### `transactionEncode`

``` swift
case transactionEncode(reason: String)
```

### `invalidRequest`

``` swift
case invalidRequest(reason: String)
```

### `noSignatures`

``` swift
case noSignatures
```

### `generic`

``` swift
case generic(reason: String)
```

### `unknownAddress`

``` swift
case unknownAddress(reason: String)
```

### `invalidCoins`

``` swift
case invalidCoins(reason: String)
```

### `sendDisabled`

``` swift
case sendDisabled
```

### `noInputs`

``` swift
case noInputs
```

### `noOutputs`

``` swift
case noOutputs
```

### `inputOutputMismatch`

``` swift
case inputOutputMismatch
```

### `gasOverflow`

``` swift
case gasOverflow(descriptor: String)
```

### `outOfGas`

``` swift
case outOfGas(descriptor: String)
```
