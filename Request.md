# Request

Request is an immutable object contains all information needed to
process a request.

``` swift
public final class Request
```

## Properties

### `header`

``` swift
var header: Header
```

### `logger`

``` swift
let logger: Logger
```

### `gasMeter`

``` swift
var gasMeter: GasMeter
```

### `eventManager`

``` swift
var eventManager: EventManager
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
