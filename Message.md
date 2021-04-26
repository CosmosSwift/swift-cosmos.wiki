# Message

``` swift
public protocol Message: ProtocolCodable 
```

## Inheritance

`ProtocolCodable`

## Requirements

### route

``` swift
var route: String 
```

### type

``` swift
var type: String 
```

### validateBasic()

``` swift
func validateBasic() throws
```

### toSign

``` swift
var toSign: Data 
```

### signers

``` swift
var signers: [AccountAddress] 
```
