# DeliveryEmail

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**To** | **[]string** | Recipient email addresses. Not taken from the customer record, so pass the customer&#39;s email here. &#x60;to&#x60;, &#x60;cc&#x60; and &#x60;bcc&#x60; together hold at most 10 addresses. | 
**Cc** | Pointer to **[]string** | Addresses to copy. | [optional] 
**Bcc** | Pointer to **[]string** | Addresses to copy unseen. | [optional] 
**Subject** | Pointer to **NullableString** |  | [optional] 
**Message** | Pointer to **NullableString** |  | [optional] 

## Methods

### NewDeliveryEmail

`func NewDeliveryEmail(to []string, ) *DeliveryEmail`

NewDeliveryEmail instantiates a new DeliveryEmail object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDeliveryEmailWithDefaults

`func NewDeliveryEmailWithDefaults() *DeliveryEmail`

NewDeliveryEmailWithDefaults instantiates a new DeliveryEmail object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTo

`func (o *DeliveryEmail) GetTo() []string`

GetTo returns the To field if non-nil, zero value otherwise.

### GetToOk

`func (o *DeliveryEmail) GetToOk() (*[]string, bool)`

GetToOk returns a tuple with the To field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTo

`func (o *DeliveryEmail) SetTo(v []string)`

SetTo sets To field to given value.


### GetCc

`func (o *DeliveryEmail) GetCc() []string`

GetCc returns the Cc field if non-nil, zero value otherwise.

### GetCcOk

`func (o *DeliveryEmail) GetCcOk() (*[]string, bool)`

GetCcOk returns a tuple with the Cc field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCc

`func (o *DeliveryEmail) SetCc(v []string)`

SetCc sets Cc field to given value.

### HasCc

`func (o *DeliveryEmail) HasCc() bool`

HasCc returns a boolean if a field has been set.

### GetBcc

`func (o *DeliveryEmail) GetBcc() []string`

GetBcc returns the Bcc field if non-nil, zero value otherwise.

### GetBccOk

`func (o *DeliveryEmail) GetBccOk() (*[]string, bool)`

GetBccOk returns a tuple with the Bcc field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBcc

`func (o *DeliveryEmail) SetBcc(v []string)`

SetBcc sets Bcc field to given value.

### HasBcc

`func (o *DeliveryEmail) HasBcc() bool`

HasBcc returns a boolean if a field has been set.

### GetSubject

`func (o *DeliveryEmail) GetSubject() string`

GetSubject returns the Subject field if non-nil, zero value otherwise.

### GetSubjectOk

`func (o *DeliveryEmail) GetSubjectOk() (*string, bool)`

GetSubjectOk returns a tuple with the Subject field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubject

`func (o *DeliveryEmail) SetSubject(v string)`

SetSubject sets Subject field to given value.

### HasSubject

`func (o *DeliveryEmail) HasSubject() bool`

HasSubject returns a boolean if a field has been set.

### SetSubjectNil

`func (o *DeliveryEmail) SetSubjectNil(b bool)`

 SetSubjectNil sets the value for Subject to be an explicit nil

### UnsetSubject
`func (o *DeliveryEmail) UnsetSubject()`

UnsetSubject ensures that no value is present for Subject, not even an explicit nil
### GetMessage

`func (o *DeliveryEmail) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *DeliveryEmail) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *DeliveryEmail) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *DeliveryEmail) HasMessage() bool`

HasMessage returns a boolean if a field has been set.

### SetMessageNil

`func (o *DeliveryEmail) SetMessageNil(b bool)`

 SetMessageNil sets the value for Message to be an explicit nil

### UnsetMessage
`func (o *DeliveryEmail) UnsetMessage()`

UnsetMessage ensures that no value is present for Message, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


