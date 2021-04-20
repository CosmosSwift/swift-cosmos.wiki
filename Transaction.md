# Transaction

``` swift
public protocol Transaction: ProtocolCodable
```

## Inheritance

`ProtocolCodable`

## Requirements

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
