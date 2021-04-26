# ModuleManager

``` swift
public class ModuleManager 
```

## Initializers

### `init(_:)`

``` swift
public init(_ modules: AppModule...) 
```

## Methods

### `setOrderInitGenesis(_:)`

``` swift
public func setOrderInitGenesis(_ moduleNames: String...) 
```

### `setOrderEndBlockers(_:)`

``` swift
public func setOrderEndBlockers(_ moduleNames: String...) 
```

### `registerRoutes(router:queryRouter:)`

``` swift
public func registerRoutes(router: Router, queryRouter: QueryRouter) 
```

### `initGenesis(request:genesisState:)`

``` swift
public func initGenesis(request: Request, genesisState: [String: JSON]) -> ResponseInitChain 
```

### `beginBlock(request:beginBlockRequest:)`

``` swift
public func beginBlock(request: Request, beginBlockRequest: RequestBeginBlock) -> ResponseBeginBlock 
```

### `endBlock(request:endBlockRequest:)`

``` swift
public func endBlock(request: Request, endBlockRequest: RequestEndBlock) -> ResponseEndBlock 
```
