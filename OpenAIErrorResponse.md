# OpenAIErrorResponse

The response struct itself when an error is thrown.

``` swift
public struct OpenAIErrorResponse: Error, Codable 
```

## Inheritance

`Codable`, `Error`

## Properties

### `error`

The error object itself.

``` swift
public let error: OpenAIErrorMessage
```
