# ChatResponse

``` swift
public struct ChatResponse: Codable, Identifiable 
```

## Inheritance

`Codable`, `Identifiable`

## Properties

### `id`

The ID of the Completion

``` swift
public let id: String
```

### `object`

The `OpenAIObject` type of the Completion

``` swift
public let object: OpenAIObject
```

### `created`

The creation date of the Completion

``` swift
public let created: Int
```

### `choices`

The output of choices the `model` made.

``` swift
public let choices: [ChatChoice]
```

### `usage`

The token usage of the Completion.

``` swift
public let usage: Usage
```
