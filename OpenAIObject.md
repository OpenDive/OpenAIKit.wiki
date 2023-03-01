# OpenAIObject

A specific type of object that OpenAI has responded with.

``` swift
public enum OpenAIObject: String, Codable 
```

## Inheritance

`Codable`, `String`

## Enumeration Cases

### `list`

A list object.

``` swift
case list
```

### `model`

A model object.

``` swift
case model
```

### `modelPermission`

A model permission object.

``` swift
case modelPermission = "model_permission"
```

### `textCompletion`

A text completion object.

``` swift
case textCompletion = "text_completion"
```

### `chatCompletion`

A Chat Completion.

``` swift
case chatCompletion = "chat.completion"
```

### `edit`

An edit object.

``` swift
case edit
```

### `embedding`

An embedding object.

``` swift
case embedding
```

### `file`

A file object.

``` swift
case file
```

### `fineTune`

A Fine-tune object.

``` swift
case fineTune = "fine-tune"
```

### `fineTuneEvent`

A Fine-tune event object.

``` swift
case fineTuneEvent = "fine-tune-event"
```
