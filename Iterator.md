# Iterator

``` swift
public protocol Iterator 
```

## Requirements

### domain

``` swift
var domain: (start: Data, end: Data) 
```

### isValid

``` swift
var isValid: Bool 
```

### next()

``` swift
mutating func next()
```

### key

``` swift
var key: Data 
```

### value

``` swift
var value: Data 
```

### error

``` swift
var error: Error? 
```

### close()

``` swift
mutating func close()
```
