# CompletionResponse

Completion Response from OpenAI

``` swift
public struct CompletionResponse: Codable, Identifiable 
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

### `model`

The model used for the Completion.

``` swift
public let model: String
```

### `choices`

The output of choices the `model` made.

``` swift
public let choices: [Choice]
```

### `usage`

The token usage of the Completion.

``` swift
public let usage: Usage
```
