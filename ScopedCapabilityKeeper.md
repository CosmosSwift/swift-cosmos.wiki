# ScopedCapabilityKeeper

``` swift
public final class ScopedCapabilityKeeper 
```

## Methods

### `authenticate(capability:name:request:)`

``` swift
public func authenticate(capability: Capability, name: String, request: Request) -> Bool 
```

### `claim(capability:name:request:)`

``` swift
public func claim(capability: Capability, name: String, request: Request) throws 
```

### `capability(name:request:)`

``` swift
public func capability(name: String, request: Request) -> Capability? 
```
