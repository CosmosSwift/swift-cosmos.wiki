# AppModule

``` swift
public protocol AppModule: AppModuleGenesis 
```

## Inheritance

[`AppModuleGenesis`](./AppModuleGenesis)

## Default Implementations

### `registerInvariants(in:)`

``` swift
func registerInvariants(in invariantRegistry: InvariantRegistry) 
```

### `route`

``` swift
var route: String 
```

### `makeHandler()`

``` swift
func makeHandler() -> Handler? 
```

### `querierRoute`

``` swift
var querierRoute: String 
```

### `makeQuerier()`

``` swift
func makeQuerier() -> Querier? 
```

### `beginBlock(request:beginBlockRequest:)`

``` swift
func beginBlock(request: Request, beginBlockRequest: RequestBeginBlock) 
```

### `endBlock(request:endBlockRequest:)`

``` swift
func endBlock(request: Request, endBlockRequest: RequestEndBlock) -> [ValidatorUpdate] 
```

## Requirements

### registerInvariants(in:​)

``` swift
func registerInvariants(in invariantRegistry: InvariantRegistry)
```

### route

``` swift
var route: String 
```

### makeHandler()

``` swift
func makeHandler() -> Handler?
```

### querierRoute

``` swift
var querierRoute: String 
```

### makeQuerier()

``` swift
func makeQuerier() -> Querier?
```

### beginBlock(request:​beginBlockRequest:​)

``` swift
func beginBlock(request: Request, beginBlockRequest: RequestBeginBlock)
```

### endBlock(request:​endBlockRequest:​)

``` swift
func endBlock(request: Request, endBlockRequest: RequestEndBlock) -> [ValidatorUpdate]
```
