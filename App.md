# App

``` swift
public protocol App 
```

## Requirements

### name

The assigned name of the app.

``` swift
var name: String 
```

### codec

``` swift
var codec: Codec 
```

### beginBlocker(request:​beginBlockRequest:​)

``` swift
func beginBlocker(request: Request, beginBlockRequest: RequestBeginBlock) -> ResponseBeginBlock
```

### endBlocker(request:​endBlockRequest:​)

``` swift
func endBlocker(request: Request, endBlockRequest: RequestEndBlock) -> ResponseEndBlock
```

### initChainer(request:​initChainRequest:​)

``` swift
func initChainer(request: Request, initChainRequest: RequestInitChain) -> ResponseInitChain
```

### load(height:​)

``` swift
func load(height: Int64) throws
```

### exportAppStateAndValidators(forZeroHeight:​jailWhiteList:​)

``` swift
func exportAppStateAndValidators(
        forZeroHeight: Bool,
        jailWhiteList: [String]
    ) throws -> (JSON, [GenesisValidator])
```

### moduleAccountAddresses

``` swift
static var moduleAccountAddresses: [String: Bool] 
```

### simulationManager

``` swift
var simulationManager: SimulationManager? 
```
