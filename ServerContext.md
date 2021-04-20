# ServerContext

``` swift
public class ServerContext
```

## Properties

### `configuration`

``` swift
var configuration: Tendermint.Configuration = .default
```

### `logger`

``` swift
var logger: Logger
```

### `codec`

``` swift
var codec: Codec
```

### `defaultHome`

``` swift
var defaultHome: String = ""
```

### `commands`

``` swift
let commands: [ParsableCommand.Type] = [
        StartCommand.self,
//        UnsafeResetAllCommand.self,
//        TenderminCommand.self,
//        ExportCommand.self,
//        VersionCommand.self
    ]
```

### `makeApp`

``` swift
var makeApp: MakeApp
```

### `exportApp`

``` swift
var exportApp: ExportApp
```

## Methods

### `makeDatabase(path:)`

``` swift
public static func makeDatabase(path: String) throws -> Database
```

### `makeTraceWriter(path:)`

``` swift
public static func makeTraceWriter(path: String) throws -> Writer
```
