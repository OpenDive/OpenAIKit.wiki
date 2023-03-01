# ChatChoice

The output choice for the Chat Ednpoint.

``` swift
public struct ChatChoice: Codable 
```

## Inheritance

`Codable`

## Properties

### `message`

The choice output itself.

``` swift
public let message: ChatMessage
```

### `index`

The index of the choice within the data array.

``` swift
public let index: Int
```

### `logprobs`

The logprobs used for the choice.

``` swift
public let logprobs: Int?
```

### `finishReason`

The choice end reason.

``` swift
public let finishReason: String?
```
