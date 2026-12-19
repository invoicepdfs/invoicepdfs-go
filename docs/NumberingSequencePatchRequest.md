# NumberingSequencePatchRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** | A label for the sequence, shown when sequences are listed; it is not part of the numbers. | [optional] 
**Prefix** | Pointer to **string** | Text at the start of every number, before the date part and counter, such as &#x60;INV-&#x60;. | [optional] 
**DatePattern** | Pointer to **string** | Text between the prefix and the counter, in which &#x60;{YYYY}&#x60;, &#x60;{YY}&#x60; and &#x60;{MM}&#x60; (braces optional) become the UTC year or month the number is issued in; empty for no date part. | [optional] 
**Padding** | Pointer to **int32** | The counter&#39;s minimum number of digits, padded with leading zeros: 5 prints 13 as &#x60;00013&#x60;. | [optional] 
**NextNumber** | Pointer to **int32** | The counter value the next number is built from. The first number a sequence issues uses it as given, whatever &#x60;reset&#x60; is, so a sequence can continue another system&#39;s numbering (&#x60;1001&#x60;). Moving it backwards can reissue a number already used. | [optional] 
**Reset** | Pointer to **string** | When the counter returns to 1: &#x60;never&#x60;, &#x60;yearly&#x60; or &#x60;monthly&#x60;. A reset happens on the first number of a new year or month after a number was issued in an earlier one; it never overrides the &#x60;next_number&#x60; a sequence starts from. | [optional] 

## Methods

### NewNumberingSequencePatchRequest

`func NewNumberingSequencePatchRequest() *NumberingSequencePatchRequest`

NewNumberingSequencePatchRequest instantiates a new NumberingSequencePatchRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNumberingSequencePatchRequestWithDefaults

`func NewNumberingSequencePatchRequestWithDefaults() *NumberingSequencePatchRequest`

NewNumberingSequencePatchRequestWithDefaults instantiates a new NumberingSequencePatchRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *NumberingSequencePatchRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *NumberingSequencePatchRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *NumberingSequencePatchRequest) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *NumberingSequencePatchRequest) HasName() bool`

HasName returns a boolean if a field has been set.

### GetPrefix

`func (o *NumberingSequencePatchRequest) GetPrefix() string`

GetPrefix returns the Prefix field if non-nil, zero value otherwise.

### GetPrefixOk

`func (o *NumberingSequencePatchRequest) GetPrefixOk() (*string, bool)`

GetPrefixOk returns a tuple with the Prefix field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrefix

`func (o *NumberingSequencePatchRequest) SetPrefix(v string)`

SetPrefix sets Prefix field to given value.

### HasPrefix

`func (o *NumberingSequencePatchRequest) HasPrefix() bool`

HasPrefix returns a boolean if a field has been set.

### GetDatePattern

`func (o *NumberingSequencePatchRequest) GetDatePattern() string`

GetDatePattern returns the DatePattern field if non-nil, zero value otherwise.

### GetDatePatternOk

`func (o *NumberingSequencePatchRequest) GetDatePatternOk() (*string, bool)`

GetDatePatternOk returns a tuple with the DatePattern field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDatePattern

`func (o *NumberingSequencePatchRequest) SetDatePattern(v string)`

SetDatePattern sets DatePattern field to given value.

### HasDatePattern

`func (o *NumberingSequencePatchRequest) HasDatePattern() bool`

HasDatePattern returns a boolean if a field has been set.

### GetPadding

`func (o *NumberingSequencePatchRequest) GetPadding() int32`

GetPadding returns the Padding field if non-nil, zero value otherwise.

### GetPaddingOk

`func (o *NumberingSequencePatchRequest) GetPaddingOk() (*int32, bool)`

GetPaddingOk returns a tuple with the Padding field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPadding

`func (o *NumberingSequencePatchRequest) SetPadding(v int32)`

SetPadding sets Padding field to given value.

### HasPadding

`func (o *NumberingSequencePatchRequest) HasPadding() bool`

HasPadding returns a boolean if a field has been set.

### GetNextNumber

`func (o *NumberingSequencePatchRequest) GetNextNumber() int32`

GetNextNumber returns the NextNumber field if non-nil, zero value otherwise.

### GetNextNumberOk

`func (o *NumberingSequencePatchRequest) GetNextNumberOk() (*int32, bool)`

GetNextNumberOk returns a tuple with the NextNumber field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextNumber

`func (o *NumberingSequencePatchRequest) SetNextNumber(v int32)`

SetNextNumber sets NextNumber field to given value.

### HasNextNumber

`func (o *NumberingSequencePatchRequest) HasNextNumber() bool`

HasNextNumber returns a boolean if a field has been set.

### GetReset

`func (o *NumberingSequencePatchRequest) GetReset() string`

GetReset returns the Reset field if non-nil, zero value otherwise.

### GetResetOk

`func (o *NumberingSequencePatchRequest) GetResetOk() (*string, bool)`

GetResetOk returns a tuple with the Reset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReset

`func (o *NumberingSequencePatchRequest) SetReset(v string)`

SetReset sets Reset field to given value.

### HasReset

`func (o *NumberingSequencePatchRequest) HasReset() bool`

HasReset returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


