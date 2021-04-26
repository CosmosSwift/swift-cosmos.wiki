# TestWire

``` swift
public struct TestWire: CoderProtocol, CoderType 
```

## Inheritance

`CoderProtocol`, `CoderType`

## Methods

### `decode(_:from:)`

``` swift
public static func decode<T: Decodable>(_: T.Type, from: Data) throws -> T 
```

### `encode(_:)`

``` swift
public static func encode<T: Encodable>(_ object: T) throws -> Data 
```

### `encode(_:int64:)`

``` swift
public static func encode(_ to: inout Data, int64: Int64) 
```

### `encode(_:int8:)`

``` swift
public static func encode(_ to: inout Data, int8: Int8) 
```

### `encode(_:bytes:)`

``` swift
public static func encode<Bytes>(_ to: inout Data, bytes: Bytes) where Bytes: DataProtocol 
```

### `mustMarshalBinaryLengthPrefixed(_:)`

``` swift
public static func mustMarshalBinaryLengthPrefixed<ProofOperator: ProofOperatorProtocol>(_: ProofOperator) -> Data 
```
