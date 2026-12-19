# ApiKeyCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** | A label to tell keys apart in lists, up to 128 characters; it grants nothing. Defaults to &#x60;default&#x60;. | [optional] [default to "default"]

## Methods

### NewApiKeyCreateRequest

`func NewApiKeyCreateRequest() *ApiKeyCreateRequest`

NewApiKeyCreateRequest instantiates a new ApiKeyCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewApiKeyCreateRequestWithDefaults

`func NewApiKeyCreateRequestWithDefaults() *ApiKeyCreateRequest`

NewApiKeyCreateRequestWithDefaults instantiates a new ApiKeyCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *ApiKeyCreateRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ApiKeyCreateRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ApiKeyCreateRequest) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *ApiKeyCreateRequest) HasName() bool`

HasName returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


