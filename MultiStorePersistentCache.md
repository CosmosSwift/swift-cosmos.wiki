# MultiStorePersistentCache

``` swift
public protocol MultiStorePersistentCache 
```

## Requirements

### storeCache(key:​store:​)

``` swift
func storeCache(key: StoreKey, store: CommitKeyValueStore) -> CommitKeyValueStore
```

### unwrap(key:​)

``` swift
func unwrap(key: StoreKey) -> CommitKeyValueStore?
```

### reset()

``` swift
func reset()
```
