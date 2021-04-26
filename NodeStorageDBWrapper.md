# NodeStorageDBWrapper

``` swift
public struct NodeStorageDBWrapper<Storage: NodeStorageProtocol>: Database where Storage.Node.Key == Data, Storage.Node.Value == Data 
```

## Inheritance

[`Database`](./Database)

## Initializers

### `init(_:)`

``` swift
public init(_ storage: Storage) 
```

## Properties

### `storage`

``` swift
public var storage: Storage
```

## Methods

### `has(key:)`

``` swift
public func has(key: Data) throws -> Bool 
```

### `get(key:)`

``` swift
public func get(key: Data) throws -> Data? 
```

### `set(key:value:)`

``` swift
public func set(key: Data, value: Data) throws 
```

### `setSync(key:value:)`

``` swift
public func setSync(key: Data, value: Data) throws 
```

### `delete(key:)`

``` swift
public func delete(key: Data) throws 
```

### `deleteSync(key:)`

``` swift
public func deleteSync(key: Data) throws 
```

### `iterator(start:end:)`

``` swift
public func iterator(start: Data, end: Data) throws -> Iterator 
```

### `reverseIterator(start:end:)`

``` swift
public func reverseIterator(start: Data, end: Data) throws -> Iterator 
```

### `close()`

``` swift
public func close() throws 
```

### `makeBatch()`

``` swift
public func makeBatch() -> Batch 
```

### `print()`

``` swift
public func print() throws 
```

### `stats()`

``` swift
public func stats() -> [String : String] 
```
