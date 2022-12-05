# UploadFileParameters

Parameter used for uploading files.

``` swift
public struct UploadFileParameters 
```

## Initializers

### `init(file:fileName:purpose:)`

``` swift
public init(
        file: Data,
        fileName: String,
        purpose: String
    ) 
```

## Properties

### `file`

Name of the [JSON Lines](https:​//jsonlines.readthedocs.io/en/latest/) file to be uploaded.

``` swift
public var file: FormData
```

If the `purpose` is set to "fine-tune", each line is a JSON record with "prompt" and "completion" fields
representing your [training examples](https://beta.openai.com/docs/guides/fine-tuning/prepare-training-data).

### `purpose`

The intended purpose of the uploaded documents.

``` swift
public var purpose: String
```

Use "fine-tune" for [Fine-tuning](https://beta.openai.com/docs/api-reference/fine-tunes).
This allows us to validate the format of the uploaded file.

### `body`

``` swift
public var body: [String: Any] 
```
