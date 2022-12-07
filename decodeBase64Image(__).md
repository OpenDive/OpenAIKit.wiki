# decodeBase64Image(\_:)

<dl>
<dt><code>os(iOS) || os(tvOS) || os(watchOS)</code></dt>
<dd>

Input a `Base64` image binary `String` to receive an `UIImage` object.

``` swift
public func decodeBase64Image(_ b64Data: String) throws -> UIImage 
```

## Parameters

  - b64Data: The `Base64` data itself in `String` form.

## Returns

A `UIImage` object.

</dd>
</dl>

# decodeBase64Image(\_:)

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

Input a `Base64` image binary `String` to receive an `NSImage` object.

``` swift
public func decodeBase64Image(_ b64Data: String) throws -> NSImage 
```

## Parameters

  - b64Data: The `Base64` data itself in `String` form.

## Returns

An `NSImage` object.

</dd>
</dl>
