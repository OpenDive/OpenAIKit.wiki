# FormData

The form query parameter used for submitting images and files with their associated endpoints.

``` swift
public struct FormData 
```

## Properties

### `data`

The binary data itself.

``` swift
public var data: Data
```

### `mimeType`

The MIME type used for the HTTP request.

``` swift
public var mimeType: String
```

### `fileName`

The name of the file.

``` swift
public var fileName: String
```
