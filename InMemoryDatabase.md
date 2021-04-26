# InMemoryDatabase

``` swift
public final class InMemoryDatabase: Database 
```

## Inheritance

[`Database`](./Database)

## Initializers

### `init()`

``` swift
public init() 
```

## Methods

### `get(key:)`

``` swift
public func get(key: Data) throws -> Data? 
```

### `has(key:)`

``` swift
public func has(key: Data) throws -> Bool 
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

### `close()`

``` swift
public func close() throws 
```

### `print()`

``` swift
public func print() throws 
```

### `stats()`

``` swift
public func stats() -> [String : String] 
```

### `makeBatch()`

``` swift
public func makeBatch() -> Batch 
```

### `iterator(start:end:)`

``` swift
public func iterator(start: Data, end: Data) throws -> Iterator 
```

### `reverseIterator(start:end:)`

``` swift
public func reverseIterator(start: Data, end: Data) throws -> Iterator 
```
