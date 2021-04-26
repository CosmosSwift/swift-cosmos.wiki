# AppModuleBasic

``` swift
public protocol AppModuleBasic 
```

## Requirements

### name

``` swift
var name: String 
```

### register(codec:​)

``` swift
func register(codec: Codec)
```

### defaultGenesis()

``` swift
func defaultGenesis() -> JSON?
```

### validateGenesis(json:​)

``` swift
func validateGenesis(json: JSON) throws
```
