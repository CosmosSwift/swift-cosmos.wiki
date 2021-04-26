# CommitMultiStore

``` swift
public protocol CommitMultiStore: Commiter, MultiStore 
```

## Inheritance

[`Commiter`](./Commiter), [`MultiStore`](./MultiStore)

## Requirements

### mountStoreWithDatabase(key:​type:​database:​)

``` swift
func mountStoreWithDatabase(key: StoreKey, type: StoreType, database: Database?)
```

### commitStore(key:​)

``` swift
func commitStore(key: StoreKey) -> CommitStore?
```

### commitKeyValueStore(key:​)

``` swift
func commitKeyValueStore(key: StoreKey) -> CommitKeyValueStore?
```

### loadLatestVersion()

``` swift
func loadLatestVersion() throws
```

### loadLatestVersionAndUpgrade(upgrades:​)

``` swift
func loadLatestVersionAndUpgrade(upgrades: StoreUpgrades) throws
```

### loadVersionAndUpgrade(version:​upgrades:​)

``` swift
func loadVersionAndUpgrade(version: Int64, upgrades: StoreUpgrades) throws
```

### load(version:​)

``` swift
func load(version: Int64) throws
```

### set(interBlockCache:​)

``` swift
func set(interBlockCache: MultiStorePersistentCache)
```
