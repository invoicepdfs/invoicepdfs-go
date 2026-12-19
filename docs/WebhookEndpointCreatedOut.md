# WebhookEndpointCreatedOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**Url** | **string** |  | 
**Description** | Pointer to **NullableString** |  | [optional] 
**Events** | **[]string** |  | 
**IsActive** | **bool** |  | 
**CreatedAt** | **string** |  | 
**UpdatedAt** | **string** |  | 
**Secret** | **NullableString** |  | 
**SecretDelivery** | Pointer to **string** | Where the signing secret is: &#x60;response&#x60; — in &#x60;secret&#x60;, above; &#x60;dashboard&#x60; — withheld from a connector sign-in, and shown by rotating the secret on the dashboard&#39;s Webhooks page; &#x60;api_key&#x60; — withheld, and obtained by rotating it with an API key. | [optional] [default to "response"]
**SecretNote** | Pointer to **NullableString** |  | [optional] 

## Methods

### NewWebhookEndpointCreatedOut

`func NewWebhookEndpointCreatedOut(id string, url string, events []string, isActive bool, createdAt string, updatedAt string, secret NullableString, ) *WebhookEndpointCreatedOut`

NewWebhookEndpointCreatedOut instantiates a new WebhookEndpointCreatedOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWebhookEndpointCreatedOutWithDefaults

`func NewWebhookEndpointCreatedOutWithDefaults() *WebhookEndpointCreatedOut`

NewWebhookEndpointCreatedOutWithDefaults instantiates a new WebhookEndpointCreatedOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *WebhookEndpointCreatedOut) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *WebhookEndpointCreatedOut) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *WebhookEndpointCreatedOut) SetId(v string)`

SetId sets Id field to given value.


### GetUrl

`func (o *WebhookEndpointCreatedOut) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *WebhookEndpointCreatedOut) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *WebhookEndpointCreatedOut) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetDescription

`func (o *WebhookEndpointCreatedOut) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *WebhookEndpointCreatedOut) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *WebhookEndpointCreatedOut) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *WebhookEndpointCreatedOut) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *WebhookEndpointCreatedOut) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *WebhookEndpointCreatedOut) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetEvents

`func (o *WebhookEndpointCreatedOut) GetEvents() []string`

GetEvents returns the Events field if non-nil, zero value otherwise.

### GetEventsOk

`func (o *WebhookEndpointCreatedOut) GetEventsOk() (*[]string, bool)`

GetEventsOk returns a tuple with the Events field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvents

`func (o *WebhookEndpointCreatedOut) SetEvents(v []string)`

SetEvents sets Events field to given value.


### GetIsActive

`func (o *WebhookEndpointCreatedOut) GetIsActive() bool`

GetIsActive returns the IsActive field if non-nil, zero value otherwise.

### GetIsActiveOk

`func (o *WebhookEndpointCreatedOut) GetIsActiveOk() (*bool, bool)`

GetIsActiveOk returns a tuple with the IsActive field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsActive

`func (o *WebhookEndpointCreatedOut) SetIsActive(v bool)`

SetIsActive sets IsActive field to given value.


### GetCreatedAt

`func (o *WebhookEndpointCreatedOut) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *WebhookEndpointCreatedOut) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *WebhookEndpointCreatedOut) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.


### GetUpdatedAt

`func (o *WebhookEndpointCreatedOut) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *WebhookEndpointCreatedOut) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *WebhookEndpointCreatedOut) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.


### GetSecret

`func (o *WebhookEndpointCreatedOut) GetSecret() string`

GetSecret returns the Secret field if non-nil, zero value otherwise.

### GetSecretOk

`func (o *WebhookEndpointCreatedOut) GetSecretOk() (*string, bool)`

GetSecretOk returns a tuple with the Secret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecret

`func (o *WebhookEndpointCreatedOut) SetSecret(v string)`

SetSecret sets Secret field to given value.


### SetSecretNil

`func (o *WebhookEndpointCreatedOut) SetSecretNil(b bool)`

 SetSecretNil sets the value for Secret to be an explicit nil

### UnsetSecret
`func (o *WebhookEndpointCreatedOut) UnsetSecret()`

UnsetSecret ensures that no value is present for Secret, not even an explicit nil
### GetSecretDelivery

`func (o *WebhookEndpointCreatedOut) GetSecretDelivery() string`

GetSecretDelivery returns the SecretDelivery field if non-nil, zero value otherwise.

### GetSecretDeliveryOk

`func (o *WebhookEndpointCreatedOut) GetSecretDeliveryOk() (*string, bool)`

GetSecretDeliveryOk returns a tuple with the SecretDelivery field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecretDelivery

`func (o *WebhookEndpointCreatedOut) SetSecretDelivery(v string)`

SetSecretDelivery sets SecretDelivery field to given value.

### HasSecretDelivery

`func (o *WebhookEndpointCreatedOut) HasSecretDelivery() bool`

HasSecretDelivery returns a boolean if a field has been set.

### GetSecretNote

`func (o *WebhookEndpointCreatedOut) GetSecretNote() string`

GetSecretNote returns the SecretNote field if non-nil, zero value otherwise.

### GetSecretNoteOk

`func (o *WebhookEndpointCreatedOut) GetSecretNoteOk() (*string, bool)`

GetSecretNoteOk returns a tuple with the SecretNote field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecretNote

`func (o *WebhookEndpointCreatedOut) SetSecretNote(v string)`

SetSecretNote sets SecretNote field to given value.

### HasSecretNote

`func (o *WebhookEndpointCreatedOut) HasSecretNote() bool`

HasSecretNote returns a boolean if a field has been set.

### SetSecretNoteNil

`func (o *WebhookEndpointCreatedOut) SetSecretNoteNil(b bool)`

 SetSecretNoteNil sets the value for SecretNote to be an explicit nil

### UnsetSecretNote
`func (o *WebhookEndpointCreatedOut) UnsetSecretNote()`

UnsetSecretNote ensures that no value is present for SecretNote, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


