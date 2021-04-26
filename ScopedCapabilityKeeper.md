# ScopedCapabilityKeeper

``` swift
public struct ScopedCapabilityKeeper 
```

## Methods

### `authenticate(capability:name:request:)`

/ NewCapability attempts to create a new capability with a given name. If the
/ capability already exists in the in-memory store, an error will be returned.
/ Otherwise, a new capability is created with the current global unique index.
/ The newly created capability has the scoped module name and capability name
/ tuple set as the initial owner. Finally, the global index is incremented along
/ with forward and reverse indexes set in the in-memory store.
/
/ Note, namespacing is completely local, which is safe since records are prefixed
/ with the module name and no two ScopedKeeper can have the same module name.

``` swift
public func authenticate(capability: Capability, name: String, request: Request) -> Bool 
```

### `claim(capability:name:request:)`

``` swift
public func claim(capability: Capability, name: String, request: Request) throws 
```

### `capability(name:request:)`

/ ReleaseCapability allows a scoped module to release a capability which it had
/ previously claimed or created. After releasing the capability, if no more
/ owners exist, the capability will be globally removed.

``` swift
public func capability(name: String, request: Request) -> Capability? 
```
