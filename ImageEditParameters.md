# ImageEditParameters

Parameter used for creating image edits

``` swift
public struct ImageEditParameters 
```

## Initializers

### `init(image:mask:prompt:numberOfImages:resolution:responseFormat:user:)`

``` swift
public init(
        image: Data,
        mask: Data,
        prompt: String,
        @Clamped(range: 1...10) numberOfImages: Int = 1,
        resolution: ImageResolutions = .large,
        responseFormat: ResponseFormat = .url,
        user: String? = nil
    ) throws 
```

### `init(image:mask:prompt:numberOfImages:resolution:responseFormat:user:)`

<dl>
<dt><code>os(iOS) || os(tvOS) || os(watchOS)</code></dt>
<dd>

``` swift
public init(
        image: UIImage,
        mask: UIImage,
        prompt: String,
        @Clamped(range: 1...10) numberOfImages: Int = 1,
        resolution: ImageResolutions = .large,
        responseFormat: ResponseFormat = .url,
        user: String? = nil
    ) throws 
```

</dd>
</dl>

### `init(image:mask:prompt:numberOfImages:resolution:responseFormat:user:)`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

``` swift
public init(
        image: NSImage,
        mask: NSImage,
        prompt: String,
        @Clamped(range: 1...10) numberOfImages: Int = 1,
        resolution: ImageResolutions = .large,
        responseFormat: ResponseFormat = .url,
        user: String? = nil
    ) throws 
```

</dd>
</dl>

## Properties

### `image`

The image to edit.

``` swift
public var image: FormData
```

Must be a valid PNG file, less than 4MB, and square. If mask is not provided,
image must have transparency, which will be used as the mask.

### `mask`

An additional image whose fully transparent areas (e.g. where alpha is zero) indicate where `image` should be edited.

``` swift
public var mask: FormData
```

Must be a valid PNG file, less than 4MB, and have the same dimensions as `image`.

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
