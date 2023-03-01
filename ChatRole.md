# ChatRole

Used for selecting who sent the message

``` swift
public enum ChatRole: String, Codable 
```

## Inheritance

`Codable`, `String`

## Enumeration Cases

### `system`

The context of the chat

``` swift
case system
```

### `user`

The main user chatting

``` swift
case user
```

### `assistant`

The main AI chatting

``` swift
case assistant
```
