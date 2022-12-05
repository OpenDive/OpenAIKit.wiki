# OpenAIError

OpenAIKit errors that are thrown depending on the context.

``` swift
public enum OpenAIError: Error 
```

## Inheritance

`Error`

## Enumeration Cases

### `noApiKey`

No API Key was provided to the OpenAIKit object.

``` swift
case noApiKey
```

### `noBody`

No body was provided to a decode URL request.

``` swift
case noBody
```

### `promptThreshold`

The amount of prompts being requested have exceeded the amount OpenAI allocates per time frame.

``` swift
case promptThreshold
```

### `invalidUrl`

An invalid URL was unwrapped / used.

``` swift
case invalidUrl
```

### `invalidData`

Invalid data was decoded / encoded.

``` swift
case invalidData
```

### `notImplemented`

The function has not been implemented yet.

``` swift
case notImplemented
```

### `unknownError`

An unknown error has occured. Please create an issue on [Github](https:​//github.com/MarcoDotIO/OpenAIKit) if this error is thrown.

``` swift
case unknownError
```
