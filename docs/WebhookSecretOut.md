# WebhookSecretOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Secret** | **NullableString** |  | 
**SecretDelivery** | Pointer to **string** | Where the signing secret is: &#x60;response&#x60; — in &#x60;secret&#x60;, above; &#x60;dashboard&#x60; — withheld from a connector sign-in, and shown by rotating the secret on the dashboard&#39;s Webhooks page; &#x60;api_key&#x60; — withheld, and obtained by rotating it with an API key. | [optional] [default to "response"]
**SecretNote** | Pointer to **NullableString** |  | [optional] 

## Methods

### NewWebhookSecretOut

`func NewWebhookSecretOut(secret NullableString, ) *WebhookSecretOut`

NewWebhookSecretOut instantiates a new WebhookSecretOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWebhookSecretOutWithDefaults

`func NewWebhookSecretOutWithDefaults() *WebhookSecretOut`

NewWebhookSecretOutWithDefaults instantiates a new WebhookSecretOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSecret

`func (o *WebhookSecretOut) GetSecret() string`

GetSecret returns the Secret field if non-nil, zero value otherwise.

### GetSecretOk

`func (o *WebhookSecretOut) GetSecretOk() (*string, bool)`

GetSecretOk returns a tuple with the Secret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecret

`func (o *WebhookSecretOut) SetSecret(v string)`

SetSecret sets Secret field to given value.


### SetSecretNil

`func (o *WebhookSecretOut) SetSecretNil(b bool)`

 SetSecretNil sets the value for Secret to be an explicit nil

### UnsetSecret
`func (o *WebhookSecretOut) UnsetSecret()`

UnsetSecret ensures that no value is present for Secret, not even an explicit nil
### GetSecretDelivery

`func (o *WebhookSecretOut) GetSecretDelivery() string`

GetSecretDelivery returns the SecretDelivery field if non-nil, zero value otherwise.

### GetSecretDeliveryOk

`func (o *WebhookSecretOut) GetSecretDeliveryOk() (*string, bool)`

GetSecretDeliveryOk returns a tuple with the SecretDelivery field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecretDelivery

`func (o *WebhookSecretOut) SetSecretDelivery(v string)`

SetSecretDelivery sets SecretDelivery field to given value.

### HasSecretDelivery

`func (o *WebhookSecretOut) HasSecretDelivery() bool`

HasSecretDelivery returns a boolean if a field has been set.

### GetSecretNote

`func (o *WebhookSecretOut) GetSecretNote() string`

GetSecretNote returns the SecretNote field if non-nil, zero value otherwise.

### GetSecretNoteOk

`func (o *WebhookSecretOut) GetSecretNoteOk() (*string, bool)`

GetSecretNoteOk returns a tuple with the SecretNote field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecretNote

`func (o *WebhookSecretOut) SetSecretNote(v string)`

SetSecretNote sets SecretNote field to given value.

### HasSecretNote

`func (o *WebhookSecretOut) HasSecretNote() bool`

HasSecretNote returns a boolean if a field has been set.

### SetSecretNoteNil

`func (o *WebhookSecretOut) SetSecretNoteNil(b bool)`

 SetSecretNoteNil sets the value for SecretNote to be an explicit nil

### UnsetSecretNote
`func (o *WebhookSecretOut) UnsetSecretNote()`

UnsetSecretNote ensures that no value is present for SecretNote, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


