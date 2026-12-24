# AuthMeAccount

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**Name** | **string** |  | 
**Email** | Pointer to **NullableString** |  | [optional] 
**EmailVerified** | Pointer to **bool** | Whether a Google or password sign-in has shown this account&#39;s email verified. | [optional] [default to false]
**CreatedAt** | **string** |  | 
**PlanId** | **string** |  | 
**PlanName** | **string** |  | 

## Methods

### NewAuthMeAccount

`func NewAuthMeAccount(id string, name string, createdAt string, planId string, planName string, ) *AuthMeAccount`

NewAuthMeAccount instantiates a new AuthMeAccount object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAuthMeAccountWithDefaults

`func NewAuthMeAccountWithDefaults() *AuthMeAccount`

NewAuthMeAccountWithDefaults instantiates a new AuthMeAccount object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *AuthMeAccount) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AuthMeAccount) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AuthMeAccount) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *AuthMeAccount) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AuthMeAccount) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AuthMeAccount) SetName(v string)`

SetName sets Name field to given value.


### GetEmail

`func (o *AuthMeAccount) GetEmail() string`

GetEmail returns the Email field if non-nil, zero value otherwise.

### GetEmailOk

`func (o *AuthMeAccount) GetEmailOk() (*string, bool)`

GetEmailOk returns a tuple with the Email field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmail

`func (o *AuthMeAccount) SetEmail(v string)`

SetEmail sets Email field to given value.

### HasEmail

`func (o *AuthMeAccount) HasEmail() bool`

HasEmail returns a boolean if a field has been set.

### SetEmailNil

`func (o *AuthMeAccount) SetEmailNil(b bool)`

 SetEmailNil sets the value for Email to be an explicit nil

### UnsetEmail
`func (o *AuthMeAccount) UnsetEmail()`

UnsetEmail ensures that no value is present for Email, not even an explicit nil
### GetEmailVerified

`func (o *AuthMeAccount) GetEmailVerified() bool`

GetEmailVerified returns the EmailVerified field if non-nil, zero value otherwise.

### GetEmailVerifiedOk

`func (o *AuthMeAccount) GetEmailVerifiedOk() (*bool, bool)`

GetEmailVerifiedOk returns a tuple with the EmailVerified field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmailVerified

`func (o *AuthMeAccount) SetEmailVerified(v bool)`

SetEmailVerified sets EmailVerified field to given value.

### HasEmailVerified

`func (o *AuthMeAccount) HasEmailVerified() bool`

HasEmailVerified returns a boolean if a field has been set.

### GetCreatedAt

`func (o *AuthMeAccount) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *AuthMeAccount) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *AuthMeAccount) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.


### GetPlanId

`func (o *AuthMeAccount) GetPlanId() string`

GetPlanId returns the PlanId field if non-nil, zero value otherwise.

### GetPlanIdOk

`func (o *AuthMeAccount) GetPlanIdOk() (*string, bool)`

GetPlanIdOk returns a tuple with the PlanId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlanId

`func (o *AuthMeAccount) SetPlanId(v string)`

SetPlanId sets PlanId field to given value.


### GetPlanName

`func (o *AuthMeAccount) GetPlanName() string`

GetPlanName returns the PlanName field if non-nil, zero value otherwise.

### GetPlanNameOk

`func (o *AuthMeAccount) GetPlanNameOk() (*string, bool)`

GetPlanNameOk returns a tuple with the PlanName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlanName

`func (o *AuthMeAccount) SetPlanName(v string)`

SetPlanName sets PlanName field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


