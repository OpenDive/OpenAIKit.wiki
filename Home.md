# Types

  - [ChatRole](./ChatRole):
    Used for selecting who sent the message
  - [FileStatus](./FileStatus):
    The uploaded status of the file.
  - [FineTuneEventInfo](./FineTuneEventInfo):
    The Fine-tune event information type.
  - [FineTuneStatus](./FineTuneStatus):
    Provides Fine-tune status information about the fine-tune model.
  - [ImageData](./ImageData):
    The image type of the image response data.
  - [ImageResolutions](./ImageResolutions):
    The image resolution being requested.
  - [ResponseFormat](./ResponseFormat):
    The type of image of the response data that will be returned
  - [ContentPolicyModels](./ContentPolicyModels):
    Two content moderations models are available: `text-moderation-stable` and `text-moderation-latest`.
    The default is `text-moderation-latest` which will be automatically upgraded over time.
    This ensures you are always using our most accurate model.
    If you use `text-moderation-stable`, we will provide advanced notice before updating the model.
    Accuracy of `text-moderation-stable` may be slightly lower than for `text-moderation-latest`.
  - [OpenAIError](./OpenAIError):
    OpenAIKit errors that are thrown depending on the context.
  - [OpenAIObject](./OpenAIObject):
    A specific type of object that OpenAI has responded with.
  - [HTTPMethod](./HTTPMethod):
    Uses URLRequest to set up a HTTPMethod, and implement default values for the method cases.
  - [ChatParameters](./ChatParameters)
  - [CompletionParameters](./CompletionParameters):
    Parameter struct used for creating GPT3 completions.
  - [EditParameters](./EditParameters):
    Parameter struct for the Edit endpoint.
  - [EmbeddingsParameters](./EmbeddingsParameters):
    Parameter used for the Embeddings endpoint.
  - [UploadFileParameters](./UploadFileParameters):
    Parameter used for uploading files.
  - [CreateFineTuneParameters](./CreateFineTuneParameters):
    Parameter struct used for creating Fine-tune jobs.
  - [ImageEditParameters](./ImageEditParameters):
    Parameter used for creating image edits
  - [ImageParameters](./ImageParameters):
    Parameter used for generating images given a prompt.
  - [ImageVariationParameters](./ImageVariationParameters):
    Parameter struct used for generating image variation(s).
  - [ContentPolicyParameters](./ContentPolicyParameters):
    The parameter struct used for the Moderations endpoint
  - [ChatResponse](./ChatResponse)
  - [CompletionResponse](./CompletionResponse):
    Completion Response from OpenAI
  - [EditResponse](./EditResponse):
    The Edit response sent from OpenAI
  - [EmbeddingsData](./EmbeddingsData):
    Contains the raw embeddings for the Embeddings endpoint
  - [EmbeddingsResponse](./EmbeddingsResponse):
    The response sent by the Embeddings endpoint.
  - [EmbeddingsUsage](./EmbeddingsUsage):
    The token usage of the Embeddings endpoint.
  - [File](./File):
    The file object used to read file information from the Files endpoint.
  - [ListFilesResponse](./ListFilesResponse):
    The response object sent by the File endpoint
  - [FineTune](./FineTune):
    The fine-tune job object itself that shows information pertaining to the job.
  - [FineTuneEvent](./FineTuneEvent):
    The struct that lists information pertaining to a Fine-tune job event.
  - [FineTuneEventsResponse](./FineTuneEventsResponse):
    The response sent by the Fine-tune Event Endpoint
  - [FineTuneHyperparamters](./FineTuneHyperparamters):
    The hyperparameters used to tweak the Fine-tune model.
  - [FineTuneTraining](./FineTuneTraining):
    The struct representing each data point within a Fine-tune training file.
  - [ListFineTuneResponse](./ListFineTuneResponse):
    The struct sent from the List Fine-tune Endpoint
  - [ImageResponse](./ImageResponse):
    The struct sent by the Images Endpoint
  - [ListModelResponse](./ListModelResponse):
    The struct sent by the List Models Endpoint
  - [Model](./Model):
    The GPT3 models used for text and code completions.
  - [ModelPermission](./ModelPermission):
    Struct containing permissions associated with the model.
  - [ContentPolicyCategories](./ContentPolicyCategories):
    The categories flagged by the Moderations endpoint.
  - [ContentPolicyCategoryScore](./ContentPolicyCategoryScore):
    The moderation score amount associated with a prompt.
  - [ContentPolicyResponse](./ContentPolicyResponse):
    The struct sent from the Moderations endpoint.
  - [ContentPolicyResult](./ContentPolicyResult):
    The result of the moderation check from the Moderations endpoint.
  - [ChatChoice](./ChatChoice):
    The output choice for the Chat Ednpoint.
  - [ChatMessage](./ChatMessage):
    The chat message object used for each chat conversation message.
  - [Choice](./Choice):
    The output completion / edit of the Completions and Edits endpoints.
  - [Configuration](./Configuration):
    The configuration object used for the OpenAIKit object to represent the organization of the user.
  - [DeleteObject](./DeleteObject):
    The struct returned from deleting a file or Fine-tune from their associated endpoints.
  - [FormData](./FormData):
    The form query parameter used for submitting images and files with their associated endpoints.
  - [OpenAIErrorMessage](./OpenAIErrorMessage):
    The struct sent if the request is malformed, or if OpenAI's server isn't functioning correctly.
  - [OpenAIErrorResponse](./OpenAIErrorResponse):
    The response struct itself when an error is thrown.
  - [Usage](./Usage):
    The amount of tokens used with any GPT3 function.

# Global Functions

  - [decodeBase64Image(\_:​)](./decodeBase64Image\(__\)):
    Input a `Base64` image binary `String` to receive an `UIImage` object.
  - [decodeBase64Image(\_:​)](./decodeBase64Image\(__\)):
    Input a `Base64` image binary `String` to receive an `NSImage` object.
  - [listModels()](./listModels\(\))
  - [retrieveModel(modelId:​)](./retrieveModel\(modelId_\))
  - [generateCompletion(parameters:​)](./generateCompletion\(parameters_\))
  - [generateEdit(parameters:​)](./generateEdit\(parameters_\))
  - [generateChatCompletion(parameters:​)](./generateChatCompletion\(parameters_\))
  - [createImage(parameters:​)](./createImage\(parameters_\))
  - [generateImageEdits(parameters:​)](./generateImageEdits\(parameters_\))
  - [generateImageVariations(parameters:​)](./generateImageVariations\(parameters_\))
  - [createEmbeddings(parameters:​)](./createEmbeddings\(parameters_\))
  - [listFiles()](./listFiles\(\))
  - [uploadFile(parameters:​)](./uploadFile\(parameters_\))
  - [deleteFile(fileId:​)](./deleteFile\(fileId_\))
  - [retrieveFile(fileId:​)](./retrieveFile\(fileId_\))
  - [retrieveFileContent(fileId:​)](./retrieveFileContent\(fileId_\))
  - [createFineTune(parameters:​)](./createFineTune\(parameters_\))
  - [listFineTunes()](./listFineTunes\(\))
  - [retrieveFineTune(fineTune:​)](./retrieveFineTune\(fineTune_\))
  - [cancelFineTune(fineTune:​)](./cancelFineTune\(fineTune_\))
  - [listFineTuneEvents(fineTune:​)](./listFineTuneEvents\(fineTune_\))
  - [deleteFineTuneModel(model:​)](./deleteFineTuneModel\(model_\))
  - [checkContentPolicy(parameters:​)](./checkContentPolicy\(parameters_\))
  - [retrieveJsonLine(\_:​with:​apiKey:​)](./retrieveJsonLine\(__with_apiKey_\)):
    Used for parsing `.jsonl` files when retrieving fine-tuning files from OpenAI's server.
  - [decodeUrl(\_:​with:​apiKey:​body:​method:​bodyRequired:​formSubmission:​)](./decodeUrl\(__with_apiKey_body_method_bodyRequired_formSubmission_\)):
    Decode a `URL` to the type `T` using either `asyncData()` for the Production Server;
    or using `decode()` for the Mock Server.
