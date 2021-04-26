# MTree

``` swift
public protocol MTree 
```

## Requirements

### has(key:​)

``` swift
func has(key: Data) throws -> Bool
```

### get(key:​)

``` swift
func get(key: Data) -> (index: Int64, value: Data?)
```

### set(key:​value:​)

``` swift
@discardableResult
    func set(key: Data, value: Data) throws -> Bool
```

### remove(key:​)

``` swift
@discardableResult
    func remove(key: Data) -> (Data?, Bool)
```

### deleteVersion(version:​)

``` swift
func deleteVersion(version: Int64) throws
```

### deleteVersions(versions:​)

``` swift
func deleteVersions(versions: [Int64]) throws
```

### version

``` swift
var version: Int64 
```

### hash

``` swift
var hash: Data 
```

### versionExists(version:​)

``` swift
func versionExists(version: Int64) -> Bool
```

### getVersioned(key:​version:​)

``` swift
func getVersioned(key: Data, version: Int64) throws -> (index: Int64, value: Data?)
```

### getVersionedWithProof(\_:​\_:​)

``` swift
func getVersionedWithProof(_ key: Data, _ version: Int64) throws -> (Data?, RangeProof<Node>)
```

### getImmutable(version:​)

``` swift
func getImmutable(version: Int64) throws -> ImmutableTree
```
