# CosmosClient

``` swift
public struct CosmosClient 
```

## Initializers

### `init(url:httpClient:)`

``` swift
public init(url: String, httpClient: HTTPClient) 
```

### `init(url:eventLoopGroupProvider:)`

``` swift
public init(url: String, eventLoopGroupProvider: HTTPClient.EventLoopGroupProvider) 
```

## Properties

### `client`

``` swift
public let client: HTTPClient
```

## Methods

### `query(path:height:prove:)`

``` swift
public func query<ResponsePayload: Codable>(path: String, height: Int64 = 0, prove: Bool = false) -> Swift.Result<(ResponsePayload, Int64), ErrorWrapper> 
```

### `queryWithData(path:data:height:prove:)`

``` swift
public func queryWithData(path: String, data: Data?, height: Int64, prove: Bool) -> Swift.Result<(Data, Int64), ErrorWrapper> 
```

### `queryWithPayload(path:data:height:prove:)`

``` swift
public func queryWithPayload<Payload: Codable, ResponsePayload: Codable>(path: String, data: Payload?, height: Int64, prove: Bool) -> Swift.Result<(ResponsePayload, Int64), ErrorWrapper> 
```
