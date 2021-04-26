# Codec

``` swift
public class Codec 
```

## Initializers

### `init()`

``` swift
public init() 
```

## Properties

### `codec`

``` swift
public static let codec 
```

### `bankCodec`

``` swift
public static let bankCodec 
```

## Methods

### `marshalJSON(value:)`

``` swift
public func marshalJSON<T: Encodable>(value: T) throws -> Data 
```

### `mustMarshalJSON(value:)`

``` swift
public func mustMarshalJSON<T: Encodable>(value: T) -> Data 
```

### `marshalBinaryLengthPrefixed(value:)`

``` swift
public func marshalBinaryLengthPrefixed<T: Encodable>(value: T) throws -> Data 
```

### `mustMarshalBinaryLengthPrefixed(value:)`

``` swift
public func mustMarshalBinaryLengthPrefixed<T: Encodable>(value: T) -> Data 
```

### `marshalBinaryBare(value:)`

``` swift
public func marshalBinaryBare<T: Encodable>(value: T) throws -> Data 
```

### `mustMarshalBinaryBare(value:)`

``` swift
public func mustMarshalBinaryBare<T: Encodable>(value: T) -> Data 
```

### `unmarshalBinaryLengthPrefixed(data:)`

``` swift
public func unmarshalBinaryLengthPrefixed<T: Decodable>(data: Data) throws -> T 
```

### `unmarshalJSON(data:)`

``` swift
public func unmarshalJSON<T: Decodable>(data: Data) throws -> T 
```

### `mustUnmarshalJSON(data:)`

``` swift
public func mustUnmarshalJSON<T: Decodable>(data: Data) -> T 
```

### `unmarshalBinaryBare(data:)`

``` swift
public func unmarshalBinaryBare<T: Decodable>(data: Data) throws -> T 
```

### `mustUnmarshalBinaryBare(data:)`

``` swift
public func mustUnmarshalBinaryBare<T: Decodable>(data: Data) -> T 
```

### `marshalJSONIndent(value:)`

``` swift
public func marshalJSONIndent<T: Encodable>(value: T) throws -> Data 
```

### `mustUnmarshalBinaryLength(data:)`

``` swift
public func mustUnmarshalBinaryLength<T: Decodable>(data: Data) -> T 
```

### `mustUnmarshalBinaryLengthPrefixed(data:)`

``` swift
public func mustUnmarshalBinaryLengthPrefixed<T: Decodable>(data: Data) -> T 
```

### `mustMarshalJSONIndent(value:)`

``` swift
public func mustMarshalJSONIndent<T: Encodable>(value: T) -> Data 
```
