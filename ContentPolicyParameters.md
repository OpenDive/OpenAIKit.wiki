# ContentPolicyParameters

The parameter struct used for the Moderations endpoint

``` swift
public struct ContentPolicyParameters 
```

## Initializers

### `init(input:model:)`

``` swift
public init(
        input: String,
        model: ContentPolicyModels = .latest
    ) 
```

## Properties

### `input`

The input text to classify.

``` swift
public var input: String
```

### `model`

Two content moderations models are available:​ `text-moderation-stable` and `text-moderation-latest`.

``` swift
public var model: ContentPolicyModels
```

The default is `text-moderation-latest` which will be automatically upgraded over time.
This ensures you are always using our most accurate model. If you use `text-moderation-stable`,
we will provide advanced notice before updating the model. Accuracy of `text-moderation-stable`
may be slightly lower than for `text-moderation-latest`.

### `body`

The body of the URL used for OpenAI API requests.

``` swift
public var body: [String: Any] 
```
