# File

The file object used to read file information from the Files endpoint.

``` swift
public struct File: Codable, Identifiable 
```

## Inheritance

`Codable`, `Identifiable`

## Properties

### `id`

The ID of the file.

``` swift
public let id: String
```

### `object`

The `OpenAIObject` object type of the file.

``` swift
public let object: OpenAIObject
```

### `bytes`

The amount of storage the file takes up in bytes.

``` swift
public let bytes: Int
```

### `createdAt`

The creation date of the file.

``` swift
public let createdAt: Int
```

### `filename`

The file's name.

``` swift
public let filename: String
```

### `purpose`

The purpose the file has. Usually is "fine-tune".

``` swift
public let purpose: String
```

### `status`

The upload status of the file.

``` swift
public let status: FileStatus?
```

### `statusDetails`

The status detail when uploading the file.

``` swift
public let statusDetails: String?
```
