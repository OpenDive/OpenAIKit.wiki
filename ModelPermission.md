# ModelPermission

Struct containing permissions associated with the model.

``` swift
public struct ModelPermission: Codable, Identifiable 
```

## Inheritance

`Codable`, `Identifiable`

## Properties

### `id`

The ID of the permission.

``` swift
public let id: String
```

### `object`

The `OpenAIObject` object type of the permission.

``` swift
public let object: OpenAIObject
```

### `created`

The creation date of the permission.

``` swift
public let created: Int
```

### `allowCreateEngine`

Does the model allow users to create an engine based on itself?

``` swift
public let allowCreateEngine: Bool
```

### `allowSampling`

Does the model allow sampling?

``` swift
public let allowSampling: Bool
```

### `allowLogprobs`

Does the model allow the use of `logprobs`?

``` swift
public let allowLogprobs: Bool
```

### `allowSearchIndices`

Does the model allow search indices?

``` swift
public let allowSearchIndices: Bool
```

### `allowView`

Is the model viewable?

``` swift
public let allowView: Bool
```

### `allowFineTuning`

Does the model allow itself to be Fine-tuned?

``` swift
public let allowFineTuning: Bool
```

### `organization`

The organization associated with the permission.

``` swift
public let organization: String
```

### `group`

The group associated with the permission.

``` swift
public let group: String?
```

### `isBlocking`

Unknown parameter. TODO:​ Figure out what the parameter means.

``` swift
public let isBlocking: Bool
```
