# FineTuneEvent

The struct that lists information pertaining to a Fine-tune job event.

``` swift
public struct FineTuneEvent: Codable, Hashable 
```

## Inheritance

`Codable`, `Hashable`

## Properties

### `object`

The `OpenAIObject` object type of the Fine-tune event.

``` swift
public let object: OpenAIObject
```

### `createdAt`

The creation date of the Fine-tune event.

``` swift
public let createdAt: Int
```

### `level`

The level status of the Fine-tune event.

``` swift
public let level: FineTuneEventInfo
```

### `message`

What the event is.

``` swift
public let message: String
```
