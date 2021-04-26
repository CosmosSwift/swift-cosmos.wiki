# Bcrypt.Algorithm

Specific BCrypt algorithm.

``` swift
public enum Algorithm: String, RawRepresentable 
```

## Inheritance

`RawRepresentable`, `String`

## Enumeration Cases

### `_2a`

older version

``` swift
case _2a = "$2a$"
```

### `_2y`

format specific to the crypt\_blowfish BCrypt implementation, identical to `2b` in all but name.

``` swift
case _2y = "$2y$"
```

### `_2b`

latest revision of the official BCrypt algorithm, current default

``` swift
case _2b = "$2b$"
```
