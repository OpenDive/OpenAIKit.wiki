# Choice

The output completion / edit of the Completions and Edits endpoints.

``` swift
public struct Choice: Codable 
```

## Inheritance

`Codable`

## Properties

### `text`

The choice output itself.

``` swift
public let text: String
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
