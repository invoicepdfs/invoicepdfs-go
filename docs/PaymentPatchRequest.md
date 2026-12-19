# PaymentPatchRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Amount** | Pointer to **string** | The amount received, as a decimal string in major units such as &#x60;53.10&#x60;: greater than zero, with at most two decimal places, the precision every document amount is calculated in. Anything else is refused with 422. Stored with two decimal places (&#x60;53.1&#x60; reads back as &#x60;53.10&#x60;). Its currency is always the invoice&#39;s, so none is sent. Recorded for your reference: the invoice&#39;s status and balance are not changed by it. | [optional] 
**PaidAt** | Pointer to **time.Time** | When the payment was received, as an ISO 8601 date-time. A UTC offset is honoured: &#x60;18:30:00+02:00&#x60; is stored and returned as &#x60;16:30:00Z&#x60;. A date-time without an offset is taken as UTC. | [optional] 
**Method** | Pointer to **NullableString** |  | [optional] 
**Reference** | Pointer to **NullableString** |  | [optional] 
**Notes** | Pointer to **NullableString** |  | [optional] 

## Methods

### NewPaymentPatchRequest

`func NewPaymentPatchRequest() *PaymentPatchRequest`

NewPaymentPatchRequest instantiates a new PaymentPatchRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPaymentPatchRequestWithDefaults

`func NewPaymentPatchRequestWithDefaults() *PaymentPatchRequest`

NewPaymentPatchRequestWithDefaults instantiates a new PaymentPatchRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAmount

`func (o *PaymentPatchRequest) GetAmount() string`

GetAmount returns the Amount field if non-nil, zero value otherwise.

### GetAmountOk

`func (o *PaymentPatchRequest) GetAmountOk() (*string, bool)`

GetAmountOk returns a tuple with the Amount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAmount

`func (o *PaymentPatchRequest) SetAmount(v string)`

SetAmount sets Amount field to given value.

### HasAmount

`func (o *PaymentPatchRequest) HasAmount() bool`

HasAmount returns a boolean if a field has been set.

### GetPaidAt

`func (o *PaymentPatchRequest) GetPaidAt() time.Time`

GetPaidAt returns the PaidAt field if non-nil, zero value otherwise.

### GetPaidAtOk

`func (o *PaymentPatchRequest) GetPaidAtOk() (*time.Time, bool)`

GetPaidAtOk returns a tuple with the PaidAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPaidAt

`func (o *PaymentPatchRequest) SetPaidAt(v time.Time)`

SetPaidAt sets PaidAt field to given value.

### HasPaidAt

`func (o *PaymentPatchRequest) HasPaidAt() bool`

HasPaidAt returns a boolean if a field has been set.

### GetMethod

`func (o *PaymentPatchRequest) GetMethod() string`

GetMethod returns the Method field if non-nil, zero value otherwise.

### GetMethodOk

`func (o *PaymentPatchRequest) GetMethodOk() (*string, bool)`

GetMethodOk returns a tuple with the Method field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMethod

`func (o *PaymentPatchRequest) SetMethod(v string)`

SetMethod sets Method field to given value.

### HasMethod

`func (o *PaymentPatchRequest) HasMethod() bool`

HasMethod returns a boolean if a field has been set.

### SetMethodNil

`func (o *PaymentPatchRequest) SetMethodNil(b bool)`

 SetMethodNil sets the value for Method to be an explicit nil

### UnsetMethod
`func (o *PaymentPatchRequest) UnsetMethod()`

UnsetMethod ensures that no value is present for Method, not even an explicit nil
### GetReference

`func (o *PaymentPatchRequest) GetReference() string`

GetReference returns the Reference field if non-nil, zero value otherwise.

### GetReferenceOk

`func (o *PaymentPatchRequest) GetReferenceOk() (*string, bool)`

GetReferenceOk returns a tuple with the Reference field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReference

`func (o *PaymentPatchRequest) SetReference(v string)`

SetReference sets Reference field to given value.

### HasReference

`func (o *PaymentPatchRequest) HasReference() bool`

HasReference returns a boolean if a field has been set.

### SetReferenceNil

`func (o *PaymentPatchRequest) SetReferenceNil(b bool)`

 SetReferenceNil sets the value for Reference to be an explicit nil

### UnsetReference
`func (o *PaymentPatchRequest) UnsetReference()`

UnsetReference ensures that no value is present for Reference, not even an explicit nil
### GetNotes

`func (o *PaymentPatchRequest) GetNotes() string`

GetNotes returns the Notes field if non-nil, zero value otherwise.

### GetNotesOk

`func (o *PaymentPatchRequest) GetNotesOk() (*string, bool)`

GetNotesOk returns a tuple with the Notes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNotes

`func (o *PaymentPatchRequest) SetNotes(v string)`

SetNotes sets Notes field to given value.

### HasNotes

`func (o *PaymentPatchRequest) HasNotes() bool`

HasNotes returns a boolean if a field has been set.

### SetNotesNil

`func (o *PaymentPatchRequest) SetNotesNil(b bool)`

 SetNotesNil sets the value for Notes to be an explicit nil

### UnsetNotes
`func (o *PaymentPatchRequest) UnsetNotes()`

UnsetNotes ensures that no value is present for Notes, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


