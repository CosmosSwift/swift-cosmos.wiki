# Database

``` swift
public protocol Database 
```

## Requirements

### get(key:​)

``` swift
func get(key: Data) throws -> Data?
```

### has(key:​)

``` swift
func has(key: Data) throws -> Bool
```

### set(key:​value:​)

``` swift
func set(key: Data, value: Data) throws
```

### setSync(key:​value:​)

``` swift
func setSync(key: Data, value: Data) throws
```

### delete(key:​)

``` swift
func delete(key: Data) throws
```

### deleteSync(key:​)

``` swift
func deleteSync(key: Data) throws
```

### iterator(start:​end:​)

``` swift
func iterator(start: Data, end: Data) throws -> Iterator
```

### reverseIterator(start:​end:​)

``` swift
func reverseIterator(start: Data, end: Data) throws -> Iterator
```

### close()

``` swift
func close() throws
```

### makeBatch()

``` swift
func makeBatch() -> Batch
```

### print()

``` swift
func print() throws
```

### stats()

``` swift
func stats() -> [String: String]
```
