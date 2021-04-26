# PrefixStore

``` swift
public final class PrefixStore: KeyValueStore 
```

## Inheritance

[`KeyValueStore`](./KeyValueStore)

## Initializers

### `init(parent:prefix:)`

``` swift
public init(parent: KeyValueStore, prefix: Data) 
```

## Properties

### `storeType`

``` swift
public var storeType: StoreType 
```

### `cacheWrap`

``` swift
public var cacheWrap: CacheWrap 
```

## Methods

### `get(key:)`

``` swift
public func get(key: Data) -> Data? 
```

### `has(key:)`

``` swift
public func has(key: Data) -> Bool 
```

### `set(key:value:)`

``` swift
public func set(key: Data, value: Data) 
```

### `delete(key:)`

``` swift
public func delete(key: Data) 
```

### `iterator(start:end:)`

``` swift
public func iterator(start: Data, end: Data) -> Iterator 
```

### `reverseIterator(start:end:)`

``` swift
public func reverseIterator(start: Data, end: Data) -> Iterator 
```

### `cacheWrapWithTrace(writer:traceContext:)`

``` swift
public func cacheWrapWithTrace(writer: Writer, traceContext: TraceContext) -> CacheWrap 
```
