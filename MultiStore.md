# MultiStore

``` swift
public protocol MultiStore: Store 
```

## Inheritance

[`Store`](./Store)

## Requirements

### cacheMultiStore

``` swift
var cacheMultiStore: CacheMultiStore 
```

### cacheMultiStore(withVersion:​)

``` swift
func cacheMultiStore(withVersion version: Int64) throws -> CacheMultiStore
```

### store(key:​)

``` swift
func store(key: StoreKey) -> Store
```

### keyValueStore(key:​)

``` swift
func keyValueStore(key: StoreKey) -> KeyValueStore
```

### isTracingEnabled

``` swift
var isTracingEnabled: Bool 
```

### set(tracer:​)

``` swift
@discardableResult
    func set(tracer: Writer?) -> MultiStore
```

### set(tracingContext:​)

``` swift
@discardableResult
    // TODO: Check if it's OK to discard the result
    // TODO: Maybe we don't need to return anything
    func set(tracingContext: TraceContext) -> MultiStore
```
