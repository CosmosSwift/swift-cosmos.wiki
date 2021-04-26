# Request

Request is an immutable object contains all information needed to
process a request.

``` swift
public final class Request 
```

## Properties

### `header`

``` swift
public var header: Header
```

### `logger`

``` swift
public let logger: Logger
```

### `gasMeter`

``` swift
public var gasMeter: GasMeter
```

### `eventManager`

``` swift
public var eventManager:  EventManager
```

## Methods

### `keyValueStore(key:)`

``` swift
public func keyValueStore(key: StoreKey) -> KeyValueStore 
```

### `transientStore(key:)`

``` swift
public func transientStore(key: StoreKey) -> KeyValueStore 
```
