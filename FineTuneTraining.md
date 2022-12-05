# FineTuneTraining

The struct representing each data point within a Fine-tune training file.

``` swift
public struct FineTuneTraining: Codable 
```

## Inheritance

`Codable`

## Properties

### `prompt`

The input the user would give to the model

``` swift
public let prompt: String
```

### `completion`

The training parameter the model will learn to match from the prompt.

``` swift
public let completion: String
```
