# DocumentIssueOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Document** | [**DocumentOut**](DocumentOut.md) |  | 
**Render** | [**RenderOut**](RenderOut.md) |  | 
**Delivery** | Pointer to [**NullableDeliveryOut**](DeliveryOut.md) |  | [optional] 
**Emailed** | **bool** | True only when an email was queued by this call. | 
**Payee** | Pointer to [**NullableDocumentIssuePayee**](DocumentIssuePayee.md) |  | [optional] 
**Steps** | [**[]DocumentIssueStep**](DocumentIssueStep.md) |  | 

## Methods

### NewDocumentIssueOut

`func NewDocumentIssueOut(document DocumentOut, render RenderOut, emailed bool, steps []DocumentIssueStep, ) *DocumentIssueOut`

NewDocumentIssueOut instantiates a new DocumentIssueOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDocumentIssueOutWithDefaults

`func NewDocumentIssueOutWithDefaults() *DocumentIssueOut`

NewDocumentIssueOutWithDefaults instantiates a new DocumentIssueOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDocument

`func (o *DocumentIssueOut) GetDocument() DocumentOut`

GetDocument returns the Document field if non-nil, zero value otherwise.

### GetDocumentOk

`func (o *DocumentIssueOut) GetDocumentOk() (*DocumentOut, bool)`

GetDocumentOk returns a tuple with the Document field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDocument

`func (o *DocumentIssueOut) SetDocument(v DocumentOut)`

SetDocument sets Document field to given value.


### GetRender

`func (o *DocumentIssueOut) GetRender() RenderOut`

GetRender returns the Render field if non-nil, zero value otherwise.

### GetRenderOk

`func (o *DocumentIssueOut) GetRenderOk() (*RenderOut, bool)`

GetRenderOk returns a tuple with the Render field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRender

`func (o *DocumentIssueOut) SetRender(v RenderOut)`

SetRender sets Render field to given value.


### GetDelivery

`func (o *DocumentIssueOut) GetDelivery() DeliveryOut`

GetDelivery returns the Delivery field if non-nil, zero value otherwise.

### GetDeliveryOk

`func (o *DocumentIssueOut) GetDeliveryOk() (*DeliveryOut, bool)`

GetDeliveryOk returns a tuple with the Delivery field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDelivery

`func (o *DocumentIssueOut) SetDelivery(v DeliveryOut)`

SetDelivery sets Delivery field to given value.

### HasDelivery

`func (o *DocumentIssueOut) HasDelivery() bool`

HasDelivery returns a boolean if a field has been set.

### SetDeliveryNil

`func (o *DocumentIssueOut) SetDeliveryNil(b bool)`

 SetDeliveryNil sets the value for Delivery to be an explicit nil

### UnsetDelivery
`func (o *DocumentIssueOut) UnsetDelivery()`

UnsetDelivery ensures that no value is present for Delivery, not even an explicit nil
### GetEmailed

`func (o *DocumentIssueOut) GetEmailed() bool`

GetEmailed returns the Emailed field if non-nil, zero value otherwise.

### GetEmailedOk

`func (o *DocumentIssueOut) GetEmailedOk() (*bool, bool)`

GetEmailedOk returns a tuple with the Emailed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmailed

`func (o *DocumentIssueOut) SetEmailed(v bool)`

SetEmailed sets Emailed field to given value.


### GetPayee

`func (o *DocumentIssueOut) GetPayee() DocumentIssuePayee`

GetPayee returns the Payee field if non-nil, zero value otherwise.

### GetPayeeOk

`func (o *DocumentIssueOut) GetPayeeOk() (*DocumentIssuePayee, bool)`

GetPayeeOk returns a tuple with the Payee field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPayee

`func (o *DocumentIssueOut) SetPayee(v DocumentIssuePayee)`

SetPayee sets Payee field to given value.

### HasPayee

`func (o *DocumentIssueOut) HasPayee() bool`

HasPayee returns a boolean if a field has been set.

### SetPayeeNil

`func (o *DocumentIssueOut) SetPayeeNil(b bool)`

 SetPayeeNil sets the value for Payee to be an explicit nil

### UnsetPayee
`func (o *DocumentIssueOut) UnsetPayee()`

UnsetPayee ensures that no value is present for Payee, not even an explicit nil
### GetSteps

`func (o *DocumentIssueOut) GetSteps() []DocumentIssueStep`

GetSteps returns the Steps field if non-nil, zero value otherwise.

### GetStepsOk

`func (o *DocumentIssueOut) GetStepsOk() (*[]DocumentIssueStep, bool)`

GetStepsOk returns a tuple with the Steps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSteps

`func (o *DocumentIssueOut) SetSteps(v []DocumentIssueStep)`

SetSteps sets Steps field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


