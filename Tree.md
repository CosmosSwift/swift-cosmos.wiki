# Tree

``` swift
public protocol Tree 
```

## Requirements

### has(\_:​)

``` swift
func has(_ key: Data) throws -> Bool
```

### get(\_:​)

``` swift
func get(_ key: Data) -> (index: Int64, value: Data?)
```

### version

``` swift
var version: Int64 
```

### hash

``` swift
var hash: Data 
```
