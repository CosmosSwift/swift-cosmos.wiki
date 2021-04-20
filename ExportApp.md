# ExportApp

``` swift
public typealias ExportApp = (
    _ logger: Logger,
    _ database: Database,
    _ traceStore: Writer?,
    _ height: Int64,
    _ forZeroHeight: Bool,
    _ jailWhiteList: [String]
) throws -> (JSON, [GenesisValidator])
```
