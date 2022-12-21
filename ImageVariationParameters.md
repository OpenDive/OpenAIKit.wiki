# ImageVariationParameters

Parameter struct used for generating image variation(s).

``` swift
public struct ImageVariationParameters 
```

## Initializers

### `init(imageData:numberOfImages:resolution:responseFormat:user:)`

``` swift
public init(
        imageData: Data,
        @Clamped(range: 1...10) numberOfImages: Int = 1,
        resolution: ImageResolutions = .large,
        responseFormat: ResponseFormat = .url,
        user: String? = nil
    ) throws 
```

### `init(image:numberOfImages:resolution:responseFormat:user:)`

<dl>
<dt><code>os(iOS) || os(tvOS) || os(watchOS)</code></dt>
<dd>

``` swift
public init(
        image: UIImage,
        @Clamped(range: 1...10) numberOfImages: Int = 1,
        resolution: ImageResolutions = .large,
        responseFormat: ResponseFormat = .url,
        user: String? = nil
    ) throws 
```

</dd>
</dl>

### `init(image:numberOfImages:resolution:responseFormat:user:)`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

``` swift
public init(
        image: NSImage,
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

The image to use as the basis for the variation(s).

``` swift
public var image: FormData
```

Must be a valid PNG file, less than 4MB, and square.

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
