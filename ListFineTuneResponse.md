# ListFineTuneResponse

The struct sent from the List Fine-tune Endpoint

``` swift
public struct ListFineTuneResponse: Codable 
```

## Inheritance

`Codable`

## Properties

### `object`

The `OpenAIObject` object type of the response.

``` swift
public let object: OpenAIObject
```

### `data`

The array of Fine-tune jobs associated with the organization.

``` swift
public let data: [FineTune]
```
