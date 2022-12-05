# EmbeddingsData

Contains the raw embeddings for the Embeddings endpoint

``` swift
public struct EmbeddingsData: Codable 
```

## Inheritance

`Codable`

## Properties

### `object`

The `OpenAIObject` object type of the Embeddings

``` swift
public let object: OpenAIObject
```

### `embedding`

The embeddings themselves

``` swift
public let embedding: [Double]
```

### `index`

The index of the embedding object within the data array.

``` swift
public let index: Int
```
