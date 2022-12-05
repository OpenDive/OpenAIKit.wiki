# ImageParameters

Parameter used for generating images given a prompt.

``` swift
public struct ImageParameters 
```

## Initializers

### `init(prompt:numberofImages:resolution:responseFormat:user:)`

``` swift
public init(
        prompt: String,
        @Clamped(range: 1...10) numberofImages: Int = 1,
        resolution: ImageResolutions = .large,
        responseFormat: ResponseFormat = .url,
        user: String? = nil
    ) 
```

## Properties

### `prompt`

A text description of the desired image(s).

``` swift
public var prompt: String
```

The maximum length is 1000 characters.

### `numberOfImages`

The number of images to generate.

``` swift
public var numberOfImages: Int
```

Must be between 1 and 10.

### `resolution`

The size of the generated images.

``` swift
public var resolution: ImageResolutions
```

Must be one of `.small`, `.medium`, or `.large`.

### `responseFormat`

The format in which the generated images are returned.

``` swift
public var responseFormat: ResponseFormat
```

Must be one of `url` or `b64_json`.

### `user`

A unique identifier representing your end-user, which can help OpenAI to monitor and detect abuse.
[Learn more.](https:​//beta.openai.com/docs/guides/safety-best-practices/end-user-ids)

``` swift
public var user: String?
```

### `body`

The body of the URL used for OpenAI API requests.

``` swift
public var body: [String: Any] 
```
