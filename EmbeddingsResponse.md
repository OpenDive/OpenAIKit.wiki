# EmbeddingsResponse

The response sent by the Embeddings endpoint.

``` swift
public struct EmbeddingsResponse: Codable 
```

## Inheritance

`Codable`

## Properties

### `object`

The `OpenAIObject` object type of this response.

``` swift
public let object: OpenAIObject
```

### `data`

The parameter containing the embedding data.

``` swift
public let data: [EmbeddingsData]
```

### `model`

The model used to generate the embeddings.

``` swift
public let model: String
```

### `usage`

The amount of tokens used by the embeddings.

``` swift
public let usage: EmbeddingsUsage
```
