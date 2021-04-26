# Extensions on MutableTree

## Properties

### `hash`

``` swift
public var hash: Data 
```

## Methods

### `deleteVersion(version:)`

``` swift
public func deleteVersion(version: Int64) throws 
```

### `deleteVersions(versions:)`

``` swift
public func deleteVersions(versions: [Int64]) throws 
```

### `versionExists(version:)`

``` swift
public func versionExists(version: Int64) -> Bool 
```

### `getVersioned(key:version:)`

``` swift
public func getVersioned(key: Data, version: Int64) throws -> (index: Int64, value: Data?) 
```

### `getImmutable(version:)`

``` swift
public func getImmutable(version: Int64) throws -> ImmutableTree 
```

### `get(key:)`

``` swift
public func get(key: Data) -> (index: Int64, value: Data?) 
```
