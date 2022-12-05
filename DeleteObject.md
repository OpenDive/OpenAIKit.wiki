# DeleteObject

The struct returned from deleting a file or Fine-tune from their associated endpoints.

``` swift
public struct DeleteObject: Codable 
```

## Inheritance

`Codable`

## Properties

### `id`

The ID of the deletion object.

``` swift
public let id: String
```

### `object`

The `OpenAIObject` object type of the deletion.

``` swift
public let object: OpenAIObject
```

### `deleted`

Is the item deleted?

``` swift
public let deleted: Bool
```
