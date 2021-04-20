# KeyValueStore

``` swift
public protocol KeyValueStore: Store
```

## Inheritance

[`Store`](./Store)

## Requirements

### get(key:​)

``` swift
func get(key: Data) -> Data?
```

### has(key:​)

``` swift
func has(key: Data) -> Bool
```

### set(key:​value:​)

``` swift
func set(key: Data, value: Data)
```

### delete(key:​)

``` swift
func delete(key: Data)
```

### iterator(start:​end:​)

``` swift
func iterator(start: Data, end: Data) -> Iterator
```

### reverseIterator(start:​end:​)

``` swift
func reverseIterator(start: Data, end: Data) -> Iterator
```
