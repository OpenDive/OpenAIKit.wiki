# ContentPolicyResponse

The struct sent from the Moderations endpoint.

``` swift
public struct ContentPolicyResponse: Codable, Identifiable 
```

## Inheritance

`Codable`, `Identifiable`

## Properties

### `id`

The ID of the Moderation response.

``` swift
public let id: String
```

### `model`

The model used for the moderation check.

``` swift
public let model: String
```

### `results`

The array of results associated with the prompt(s).

``` swift
public let results: [ContentPolicyResult]
```
