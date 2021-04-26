# Subspace

``` swift
public struct Subspace 
```

## Methods

### `with(keyTable:)`

``` swift
public func with(keyTable: KeyTable) -> Subspace 
```

### `get(request:key:)`

``` swift
public func get<T: Decodable>(request: Request, key: Data) -> T? 
```

### `set(request:key:value:)`

``` swift
public func set<T: Encodable>(request: Request, key: Data, value: T) 
```

### `setParameterSet(request:parameterSet:)`

``` swift
public func setParameterSet(request: Request, parameterSet: ParameterSet) 
```
