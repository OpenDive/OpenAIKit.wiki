# OpenAIErrorMessage

The struct sent if the request is malformed, or if OpenAI's server isn't functioning correctly.

``` swift
public struct OpenAIErrorMessage: Error, Codable 
```

## Inheritance

`Codable`, `Error`

## Properties

### `message`

The message associated with the error.

``` swift
public let message: String
```

### `type`

The type of error the object is.

``` swift
public let type: String
```

### `param`

The parameters of the error.

``` swift
public let param: String?
```

### `code`

The code associated with the error.

``` swift
public let code: String?
```
