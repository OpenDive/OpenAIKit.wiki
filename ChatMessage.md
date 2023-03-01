# ChatMessage

The chat message object used for each chat conversation message.

``` swift
public struct ChatMessage: Codable, Identifiable 
```

## Inheritance

`Codable`, `Identifiable`

## Initializers

### `init(role:content:)`

``` swift
public init(role: ChatRole, content: String) 
```

## Properties

### `id`

ID used for iterating through list of chat messages

``` swift
public var id = UUID().uuidString
```

### `role`

The person sending the message

``` swift
public let role: ChatRole
```

### `content`

The message itself

``` swift
public let content: String
```

### `body`

``` swift
public var body: [String: String] 
```
