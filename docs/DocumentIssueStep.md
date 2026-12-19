# DocumentIssueStep

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Step** | **string** |  | 
**Outcome** | **string** |  | 
**Reason** | Pointer to **NullableString** |  | [optional] 

## Methods

### NewDocumentIssueStep

`func NewDocumentIssueStep(step string, outcome string, ) *DocumentIssueStep`

NewDocumentIssueStep instantiates a new DocumentIssueStep object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDocumentIssueStepWithDefaults

`func NewDocumentIssueStepWithDefaults() *DocumentIssueStep`

NewDocumentIssueStepWithDefaults instantiates a new DocumentIssueStep object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetStep

`func (o *DocumentIssueStep) GetStep() string`

GetStep returns the Step field if non-nil, zero value otherwise.

### GetStepOk

`func (o *DocumentIssueStep) GetStepOk() (*string, bool)`

GetStepOk returns a tuple with the Step field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStep

`func (o *DocumentIssueStep) SetStep(v string)`

SetStep sets Step field to given value.


### GetOutcome

`func (o *DocumentIssueStep) GetOutcome() string`

GetOutcome returns the Outcome field if non-nil, zero value otherwise.

### GetOutcomeOk

`func (o *DocumentIssueStep) GetOutcomeOk() (*string, bool)`

GetOutcomeOk returns a tuple with the Outcome field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOutcome

`func (o *DocumentIssueStep) SetOutcome(v string)`

SetOutcome sets Outcome field to given value.


### GetReason

`func (o *DocumentIssueStep) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *DocumentIssueStep) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *DocumentIssueStep) SetReason(v string)`

SetReason sets Reason field to given value.

### HasReason

`func (o *DocumentIssueStep) HasReason() bool`

HasReason returns a boolean if a field has been set.

### SetReasonNil

`func (o *DocumentIssueStep) SetReasonNil(b bool)`

 SetReasonNil sets the value for Reason to be an explicit nil

### UnsetReason
`func (o *DocumentIssueStep) UnsetReason()`

UnsetReason ensures that no value is present for Reason, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


