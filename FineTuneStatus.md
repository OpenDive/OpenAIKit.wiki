# FineTuneStatus

Provides Fine-tune status information about the fine-tune model.

``` swift
public enum FineTuneStatus: String, Codable 
```

## Inheritance

`Codable`, `String`

## Enumeration Cases

### `pending`

The model is pending being fine-tuned.

``` swift
case pending
```

### `succeeded`

The model succeeded in being fine-tuned.

``` swift
case succeeded
```

### `running`

The model is currently being ran on a given prompt.

``` swift
case running
```

### `cancelled`

The job running the model's fine-tuning was cancelled.

``` swift
case cancelled
```
