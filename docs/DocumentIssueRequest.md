# DocumentIssueRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Email** | [**NullableDeliveryEmail**](DeliveryEmail.md) |  | 
**Render** | Pointer to [**DocumentRenderOptions**](DocumentRenderOptions.md) |  | [optional] 

## Methods

### NewDocumentIssueRequest

`func NewDocumentIssueRequest(email NullableDeliveryEmail, ) *DocumentIssueRequest`

NewDocumentIssueRequest instantiates a new DocumentIssueRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDocumentIssueRequestWithDefaults

`func NewDocumentIssueRequestWithDefaults() *DocumentIssueRequest`

NewDocumentIssueRequestWithDefaults instantiates a new DocumentIssueRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEmail

`func (o *DocumentIssueRequest) GetEmail() DeliveryEmail`

GetEmail returns the Email field if non-nil, zero value otherwise.

### GetEmailOk

`func (o *DocumentIssueRequest) GetEmailOk() (*DeliveryEmail, bool)`

GetEmailOk returns a tuple with the Email field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmail

`func (o *DocumentIssueRequest) SetEmail(v DeliveryEmail)`

SetEmail sets Email field to given value.


### SetEmailNil

`func (o *DocumentIssueRequest) SetEmailNil(b bool)`

 SetEmailNil sets the value for Email to be an explicit nil

### UnsetEmail
`func (o *DocumentIssueRequest) UnsetEmail()`

UnsetEmail ensures that no value is present for Email, not even an explicit nil
### GetRender

`func (o *DocumentIssueRequest) GetRender() DocumentRenderOptions`

GetRender returns the Render field if non-nil, zero value otherwise.

### GetRenderOk

`func (o *DocumentIssueRequest) GetRenderOk() (*DocumentRenderOptions, bool)`

GetRenderOk returns a tuple with the Render field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRender

`func (o *DocumentIssueRequest) SetRender(v DocumentRenderOptions)`

SetRender sets Render field to given value.

### HasRender

`func (o *DocumentIssueRequest) HasRender() bool`

HasRender returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


