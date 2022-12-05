# EditResponse

The Edit response sent from OpenAI

``` swift
public struct EditResponse: Codable 
```

## Inheritance

`Codable`

## Properties

### `object`

The type of `OpenAIObject` the Edit is.

``` swift
public let object: OpenAIObject
```

### `created`

When the Edit was created.

``` swift
public let created: Int
```

### `choices`

The choice outputs for the Edit.

``` swift
public let choices: [Choice]
```

### `usage`

The amount of tokens used by the Edit.

``` swift
public let usage: Usage
```
