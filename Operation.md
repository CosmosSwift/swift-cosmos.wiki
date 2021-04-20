# Operation

``` swift
public typealias Operation = (
    _ random: RandomNumber,
    _ app: BaseApp,
    _ request: Request,
    _ accounts: [Account],
    _ chainID: String
) throws -> (OperationMessage, [FutureOperation])
```
