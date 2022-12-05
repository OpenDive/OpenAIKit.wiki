# ListModelResponse

The struct sent by the List Models Endpoint

``` swift
public struct ListModelResponse: Codable 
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

The array of models that OpenAI has for use.

``` swift
public let data: [Model]
```
