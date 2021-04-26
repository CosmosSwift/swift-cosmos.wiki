# TestHasher

``` swift
public struct TestHasher: HasherProtocol 
```

## Inheritance

`HasherProtocol`

## Nested Type Aliases

### `Coder`

``` swift
public typealias Coder = TestWire
```

### `Hash`

``` swift
public typealias Hash = Foundation.Data
```

## Initializers

### `init?(bytes:)`

``` swift
public init?<Data>(bytes: Data) where Data: DataProtocol 
```

## Properties

### `hash`

``` swift
public var hash: Hash 
```

## Methods

### `hash(_:)`

``` swift
public static func hash<DataType>(_ value: DataType) -> Hash where DataType: DataProtocol 
```
