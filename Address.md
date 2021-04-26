# Address

``` swift
public protocol Address: Codable, CustomStringConvertible 
```

## Inheritance

`Codable`, `CustomStringConvertible`

## Requirements

### equals(\_:​)

``` swift
func equals(_ other: Address) -> Bool
```

### isEmpty

``` swift
var isEmpty: Bool 
```

### marshal()

``` swift
func marshal() throws -> Data
```

### marshalJSON()

``` swift
func marshalJSON() throws -> Data
```

### data

``` swift
var data: Data 
```
