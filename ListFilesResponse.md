# ListFilesResponse

The response object sent by the File endpoint

``` swift
public struct ListFilesResponse: Codable 
```

## Inheritance

`Codable`

## Properties

### `object`

The `OpenAIObject` type of the response.

``` swift
public let object: OpenAIObject
```

### `data`

The array of files sent from the server.

``` swift
public let data: [File]
```
