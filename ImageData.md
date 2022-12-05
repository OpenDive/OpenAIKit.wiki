# ImageData

The image type of the image response data.

``` swift
public enum ImageData: Codable 
```

## Inheritance

`Codable`

## Initializers

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

## Enumeration Cases

### `url`

The image is stored as a URL string.

``` swift
case url(String)
```

### `b64Json`

The image is stored as a Base64 binary.

``` swift
case b64Json(String)
```

## Properties

### `image`

The image itself.

``` swift
public var image: String 
```
