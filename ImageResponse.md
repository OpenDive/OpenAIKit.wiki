# ImageResponse

The struct sent by the Images Endpoint

``` swift
public struct ImageResponse: Codable 
```

## Inheritance

`Codable`

## Properties

### `created`

The creation date of the response.

``` swift
public let created: Int
```

### `data`

The data sent within the response containing either `URL` or `Base64` data.

``` swift
public let data: [ImageData]
```
