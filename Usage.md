# Usage

The amount of tokens used with any GPT3 function.

``` swift
public struct Usage: Codable 
```

## Inheritance

`Codable`

## Properties

### `promptTokens`

The amount of tokens used by a prompt.

``` swift
public let promptTokens: Int
```

### `completionTokens`

The amount of tokens used by the completion.

``` swift
public let completionTokens: Int
```

### `totalTokens`

The total amount of tokens used by the request.

``` swift
public let totalTokens: Int
```
