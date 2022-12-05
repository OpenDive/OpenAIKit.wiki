# FineTune

The fine-tune job object itself that shows information pertaining to the job.

``` swift
public struct FineTune: Codable, Identifiable 
```

## Inheritance

`Codable`, `Identifiable`

## Initializers

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

## Properties

### `id`

The ID of the Fine-tune job.

``` swift
public let id: String
```

### `object`

The `OpenAIObject` object type of the Fine-tune job.

``` swift
public let object: OpenAIObject
```

### `model`

The model used for the Fine-tune job.

``` swift
public let model: String
```

### `createdAt`

The creation date of the Fine-tune job.

``` swift
public let createdAt: Int
```

### `events`

The array of events pertaining to the Fine-tune job.

``` swift
public let events: [FineTuneEvent]
```

### `fineTunedModel`

Unknown functionality. TODO:​ Find function of parameter.

``` swift
public let fineTunedModel: String?
```

### `hyperparams`

The hyperparameters used for tweaking the Fine-tuned model.

``` swift
public let hyperparams: FineTuneHyperparamters
```

### `organizationId`

The organization ID associated with the Fine-tune.

``` swift
public let organizationId: String
```

### `resultFiles`

List of files associated with test metrics.

``` swift
public let resultFiles: [File]
```

### `status`

The Fine-tune job status.

``` swift
public let status: FineTuneStatus
```

### `validationFiles`

The files used for editing hyperparameters for the Fine-tune model.

``` swift
public let validationFiles: [File]
```

### `trainingFiles`

The files used for training the Fine-tuned model.

``` swift
public let trainingFiles: [File]
```

### `updatedAt`

The most recent updated time of the Fine-tune job.

``` swift
public let updatedAt: Int
```
