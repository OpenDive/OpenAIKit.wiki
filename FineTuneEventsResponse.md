# FineTuneEventsResponse

The response sent by the Fine-tune Event Endpoint

``` swift
public struct FineTuneEventsResponse: Codable 
```

## Inheritance

`Codable`

## Properties

### `object`

The `OpenAIObject` object type of the response

``` swift
public let object: OpenAIObject
```

### `data`

The array of events associated with the Fine-tune job.

``` swift
public let data: [FineTuneEvent]
```
