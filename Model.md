# Model

The GPT3 models used for text and code completions.

``` swift
public struct Model: Codable, Identifiable 
```

## Inheritance

`Codable`, `Identifiable`

## Properties

### `id`

The ID of the model.

``` swift
public let id: String
```

### `object`

The `OpenAIObject` object type of the model.

``` swift
public let object: OpenAIObject
```

### `created`

The creation date of the model.

``` swift
public let created: Int
```

### `ownedBy`

The owner of the model.

``` swift
public let ownedBy: String
```

### `permission`

Permissions associated with the model.

``` swift
public let permission: [ModelPermission]
```

### `root`

The root model of the current model.

``` swift
public let root: String
```

### `parent`

The parent model of the current model.

``` swift
public let parent: String?
```
