# GenesisDocument

``` swift
public struct GenesisDocument<AppState: Codable>: Codable
```

## Inheritance

`Codable`

## Initializers

### `init(jsonData:)`

``` swift
public init(jsonData: Data) throws
```

### `init(fileAtPath:)`

``` swift
public init(fileAtPath path: String) throws
```

## Properties

### `chainID`

``` swift
var chainID: String
```

### `validators`

``` swift
var validators: [GenesisValidator]?
```

### `appState`

``` swift
var appState: AppState?
```

## Methods

### `save(atFilePath:)`

``` swift
public func save(atFilePath path: String) throws
```

### `validateAndComplete()`

``` swift
public mutating func validateAndComplete() throws
```

### `exportGenesisFile(atPath:)`

``` swift
mutating public func exportGenesisFile(atPath genesisFilePath: String) throws
```
