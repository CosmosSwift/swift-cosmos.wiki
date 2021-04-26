# BaseApp

``` swift
open class BaseApp: Sealable 
```

## Inheritance

`ABCIApplication`, [`Sealable`](./Sealable)

## Initializers

### `init(name:logger:database:transactionDecoder:options:)`

``` swift
public init(
        name: String,
        logger: Logger,
        database: Database,
        transactionDecoder: @escaping TransactionDecoder,
        options: [(BaseApp) -> Void] = []
    ) 
```

## Properties

### `name`

Application name from abci.Info

``` swift
public var name: String
```

### `router`

``` swift
public var router: Router
```

### `queryRouter`

``` swift
public var queryRouter: QueryRouter
```

## Methods

### `initChain(request:)`

``` swift
public func initChain(request: RequestInitChain) -> ResponseInitChain 
```

### `info(request:)`

``` swift
public func info(request: RequestInfo) -> ResponseInfo 
```

### `beginBlock(request:)`

``` swift
public func beginBlock(request: RequestBeginBlock) -> ResponseBeginBlock 
```

### `endBlock(request:)`

``` swift
public func endBlock(request: RequestEndBlock) -> ResponseEndBlock 
```

### `checkTx(request:)`

``` swift
public func checkTx(request: RequestCheckTx) -> ResponseCheckTx 
```

### `deliverTx(request:)`

``` swift
public func deliverTx(request: RequestDeliverTx) -> ResponseDeliverTx 
```

### `commit()`

``` swift
public func commit() -> ResponseCommit 
```

### `query(request:)`

``` swift
public func query(request: RequestQuery<Data>) -> ResponseQuery<Data> 
```

### `listSnapshots()`

``` swift
public func listSnapshots() -> ResponseListSnapshots 
```

### `offerSnapshot(request:)`

``` swift
public func offerSnapshot(request: RequestOfferSnapshot) -> ResponseOfferSnapshot 
```

### `loadSnapshotChunk(request:)`

``` swift
public func loadSnapshotChunk(request: RequestLoadSnapshotChunk) -> ResponseLoadSnapshotChunk 
```

### `applySnapshotChunk(request:)`

``` swift
public func applySnapshotChunk(request: RequestApplySnapshotChunk) -> ResponseApplySnapshotChunk 
```

### `mountKeyValueStores(keys:)`

``` swift
public func mountKeyValueStores(keys: [String: KeyValueStoreKey]) 
```

### `mountTransientStores(keys:)`

``` swift
public func mountTransientStores(keys: [String: TransientStoreKey]) 
```

### `loadLatestVersion(baseKey:)`

``` swift
public func loadLatestVersion(baseKey: KeyValueStoreKey) throws 
```

### `load(version:baseKey:)`

``` swift
public func load(version: Int64, baseKey: KeyValueStoreKey) throws 
```

### `setName(_:)`

``` swift
public func setName(_ name: String) 
```

### `setAppVersion(version:)`

``` swift
public func setAppVersion(version: String) 
```

### `setDatabase(database:)`

``` swift
public func setDatabase(database: Database) 
```

### `setCommitMultiStore(commitMultiStore:)`

``` swift
public func setCommitMultiStore(commitMultiStore: CommitMultiStore) 
```

### `setInitChainer(_:)`

``` swift
public func setInitChainer(_ initChainer: @escaping InitChainer) 
```

### `setBeginBlocker(_:)`

``` swift
public func setBeginBlocker(_ beginBlocker: @escaping BeginBlocker) 
```

### `setEndBlocker(_:)`

``` swift
public func setEndBlocker(_ endBlocker: @escaping EndBlocker) 
```

### `setAnteHandler(_:)`

``` swift
public func setAnteHandler(_ anteHandler: @escaping AnteHandler) 
```

### `setAddrPeerFilter(_:)`

``` swift
public func setAddrPeerFilter(_ peerFilter: @escaping PeerFilter) 
```

### `setIDPeerFilter(_:)`

``` swift
public func setIDPeerFilter(_ peerFilter: @escaping PeerFilter) 
```

### `setFauxMerkleMode()`

``` swift
public func setFauxMerkleMode() 
```

### `setCommitMultiStoreTracer(tracer:)`

``` swift
public func setCommitMultiStoreTracer(tracer: Writer?) 
```

### `setStoreLoader(loader:)`

``` swift
public func setStoreLoader(loader: @escaping StoreLoader) 
```

### `SetRouter(router:)`

``` swift
public func SetRouter(router: Router) 
```
