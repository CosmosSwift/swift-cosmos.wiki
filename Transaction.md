# Transaction

``` swift
public protocol Transaction: ProtocolCodable 
```

## Inheritance

`ProtocolCodable`

## Requirements

### init(messages:​fee:​signatures:​memo:​)

``` swift
init(messages: [Message], fee: StandardFee, signatures: [StandardSignature], memo: String)
```

### encoded

``` swift
var encoded: Data? 
```

### messages

``` swift
var messages: [Message] 
```

### validateBasic()

``` swift
func validateBasic() throws
```
