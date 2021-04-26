# IAVLIterator

``` swift
public struct IAVLIterator<Storage: NodeStorageProtocol>: Iterator where Storage.Key == Data, Storage.Value == Data 
```

## Inheritance

[`Iterator`](./Iterator)

## Initializers

### `init(_:_:_:_:)`

``` swift
public init(_ tree: Storage, _ start: Data, _ end: Data, _ ascending: Bool) 
```

## Properties

### `error`

``` swift
public var error: Swift.Error? 
```

### `domain`

``` swift
public var domain: (start: Data, end: Data)
```

### `isValid`

``` swift
public var isValid: Bool =  false
```

### `key`

``` swift
public var key: Data
```

### `value`

``` swift
public var value: Data
```

## Methods

### `next()`

``` swift
public mutating func next() 
```

### `close()`

``` swift
public mutating func close() 
```
