# ContentPolicyResult

The result of the moderation check from the Moderations endpoint.

``` swift
public struct ContentPolicyResult: Codable 
```

## Inheritance

`Codable`

## Properties

### `categories`

The flagged categories.

``` swift
public let categories: ContentPolicyCategories
```

### `categoryScores`

The score associated with each category.

``` swift
public let categoryScores: ContentPolicyCategoryScore
```

### `flagged`

Is the prompt flagged by the Moderations endpoint?

``` swift
public let flagged: Bool
```
