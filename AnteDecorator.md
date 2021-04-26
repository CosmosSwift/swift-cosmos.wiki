# AnteDecorator

``` swift
public protocol AnteDecorator 
```

## Requirements

### anteHandle(request:​transaction:​simulate:​next:​)

``` swift
func anteHandle(
        request: Request,
        transaction: Transaction,
        simulate: Bool,
        next: AnteHandler?
    ) throws -> Request
```
