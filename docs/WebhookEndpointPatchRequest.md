# WebhookEndpointPatchRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Url** | Pointer to **string** | A public https:// URL to deliver to. Private and local addresses are refused. | [optional] 
**Description** | Pointer to **NullableString** |  | [optional] 
**Events** | Pointer to **[]string** | Event types this endpoint receives, or &#x60;*&#x60; for all of them. Valid names: &#x60;document.created&#x60;, &#x60;document.finalized&#x60;, &#x60;document.sent&#x60;, &#x60;document.paid&#x60;, &#x60;document.unpaid&#x60;, &#x60;document.voided&#x60;, &#x60;document.archived&#x60;, &#x60;document.restored&#x60;, &#x60;render.queued&#x60;, &#x60;render.completed&#x60;, &#x60;render.failed&#x60;, &#x60;batch.completed&#x60;, &#x60;batch.failed&#x60;, &#x60;delivery.sent&#x60;, &#x60;delivery.failed&#x60;, &#x60;recurring_invoice.invoice_generated&#x60;. At least one is required: an empty list, an endpoint that would never receive anything, is refused with 422, as is an unknown name. To stop deliveries for a while, set &#x60;is_active&#x60; to false. Names from before the current list are accepted and stored as their current form (&#x60;invoice.paid&#x60; becomes &#x60;document.paid&#x60;, &#x60;document.void&#x60; becomes &#x60;document.voided&#x60;). Replaces the stored list whole. | [optional] 
**IsActive** | Pointer to **bool** | false stops new events being delivered here while keeping the endpoint and its history; true resumes. | [optional] 

## Methods

### NewWebhookEndpointPatchRequest

`func NewWebhookEndpointPatchRequest() *WebhookEndpointPatchRequest`

NewWebhookEndpointPatchRequest instantiates a new WebhookEndpointPatchRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWebhookEndpointPatchRequestWithDefaults

`func NewWebhookEndpointPatchRequestWithDefaults() *WebhookEndpointPatchRequest`

NewWebhookEndpointPatchRequestWithDefaults instantiates a new WebhookEndpointPatchRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetUrl

`func (o *WebhookEndpointPatchRequest) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *WebhookEndpointPatchRequest) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *WebhookEndpointPatchRequest) SetUrl(v string)`

SetUrl sets Url field to given value.

### HasUrl

`func (o *WebhookEndpointPatchRequest) HasUrl() bool`

HasUrl returns a boolean if a field has been set.

### GetDescription

`func (o *WebhookEndpointPatchRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *WebhookEndpointPatchRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *WebhookEndpointPatchRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *WebhookEndpointPatchRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *WebhookEndpointPatchRequest) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *WebhookEndpointPatchRequest) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetEvents

`func (o *WebhookEndpointPatchRequest) GetEvents() []string`

GetEvents returns the Events field if non-nil, zero value otherwise.

### GetEventsOk

`func (o *WebhookEndpointPatchRequest) GetEventsOk() (*[]string, bool)`

GetEventsOk returns a tuple with the Events field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvents

`func (o *WebhookEndpointPatchRequest) SetEvents(v []string)`

SetEvents sets Events field to given value.

### HasEvents

`func (o *WebhookEndpointPatchRequest) HasEvents() bool`

HasEvents returns a boolean if a field has been set.

### GetIsActive

`func (o *WebhookEndpointPatchRequest) GetIsActive() bool`

GetIsActive returns the IsActive field if non-nil, zero value otherwise.

### GetIsActiveOk

`func (o *WebhookEndpointPatchRequest) GetIsActiveOk() (*bool, bool)`

GetIsActiveOk returns a tuple with the IsActive field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsActive

`func (o *WebhookEndpointPatchRequest) SetIsActive(v bool)`

SetIsActive sets IsActive field to given value.

### HasIsActive

`func (o *WebhookEndpointPatchRequest) HasIsActive() bool`

HasIsActive returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


