# AppModuleGenesis

``` swift
public protocol AppModuleGenesis: AppModuleBasic 
```

## Inheritance

[`AppModuleBasic`](./AppModuleBasic)

## Requirements

### initGenesis(request:​json:​)

``` swift
func initGenesis(request: Request, json: JSON) -> [ValidatorUpdate]
```

### exportGenesis(request:​)

``` swift
func exportGenesis(request: Request) -> JSON
```
