# ServerContext

``` swift
public class ServerContext 
```

## Properties

### `configuration`

``` swift
public static var configuration: Tendermint.Configuration = .default
```

### `logger`

``` swift
public static var logger: Logger 
```

### `codec`

``` swift
public static var codec: Codec 
```

### `defaultHome`

``` swift
public static var defaultHome: String = ""
```

### `commands`

``` swift
public static let commands: [ParsableCommand.Type] = [
        StartCommand.self,
//        UnsafeResetAllCommand.self,
//        TenderminCommand.self,
//        ExportCommand.self,
//        VersionCommand.self
    ]
```

### `makeApp`

``` swift
public static var makeApp: MakeApp 
```

### `exportApp`

``` swift
public static var exportApp: ExportApp 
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
