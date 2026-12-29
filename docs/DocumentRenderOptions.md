# DocumentRenderOptions

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**TemplateId** | Pointer to **NullableString** |  | [optional] 
**TemplateVersion** | Pointer to **NullableInt32** |  | [optional] 
**PageSize** | Pointer to **string** | &#x60;LETTER&#x60; or &#x60;A4&#x60;. | [optional] [default to "LETTER"]
**ExpiresIn** | Pointer to **int32** | How long the render stays downloadable, in seconds (1 minute to 7 days). It is also the lifetime of the signature in &#x60;download_url&#x60;, which is why it is bounded: an unbounded value meant an unbounded grant. A value below the floor used to be accepted and produced a render that had already expired. | [optional] [default to 3600]
**Format** | Pointer to **string** | &#x60;facturx_pdf&#x60; embeds the EN 16931 CII XML in a PDF/A-3, which is what a French or German counterparty means by Factur-X or ZUGFeRD. | [optional] [default to "pdf"]

## Methods

### NewDocumentRenderOptions

`func NewDocumentRenderOptions() *DocumentRenderOptions`

NewDocumentRenderOptions instantiates a new DocumentRenderOptions object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDocumentRenderOptionsWithDefaults

`func NewDocumentRenderOptionsWithDefaults() *DocumentRenderOptions`

NewDocumentRenderOptionsWithDefaults instantiates a new DocumentRenderOptions object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTemplateId

`func (o *DocumentRenderOptions) GetTemplateId() string`

GetTemplateId returns the TemplateId field if non-nil, zero value otherwise.

### GetTemplateIdOk

`func (o *DocumentRenderOptions) GetTemplateIdOk() (*string, bool)`

GetTemplateIdOk returns a tuple with the TemplateId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTemplateId

`func (o *DocumentRenderOptions) SetTemplateId(v string)`

SetTemplateId sets TemplateId field to given value.

### HasTemplateId

`func (o *DocumentRenderOptions) HasTemplateId() bool`

HasTemplateId returns a boolean if a field has been set.

### SetTemplateIdNil

`func (o *DocumentRenderOptions) SetTemplateIdNil(b bool)`

 SetTemplateIdNil sets the value for TemplateId to be an explicit nil

### UnsetTemplateId
`func (o *DocumentRenderOptions) UnsetTemplateId()`

UnsetTemplateId ensures that no value is present for TemplateId, not even an explicit nil
### GetTemplateVersion

`func (o *DocumentRenderOptions) GetTemplateVersion() int32`

GetTemplateVersion returns the TemplateVersion field if non-nil, zero value otherwise.

### GetTemplateVersionOk

`func (o *DocumentRenderOptions) GetTemplateVersionOk() (*int32, bool)`

GetTemplateVersionOk returns a tuple with the TemplateVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTemplateVersion

`func (o *DocumentRenderOptions) SetTemplateVersion(v int32)`

SetTemplateVersion sets TemplateVersion field to given value.

### HasTemplateVersion

`func (o *DocumentRenderOptions) HasTemplateVersion() bool`

HasTemplateVersion returns a boolean if a field has been set.

### SetTemplateVersionNil

`func (o *DocumentRenderOptions) SetTemplateVersionNil(b bool)`

 SetTemplateVersionNil sets the value for TemplateVersion to be an explicit nil

### UnsetTemplateVersion
`func (o *DocumentRenderOptions) UnsetTemplateVersion()`

UnsetTemplateVersion ensures that no value is present for TemplateVersion, not even an explicit nil
### GetPageSize

`func (o *DocumentRenderOptions) GetPageSize() string`

GetPageSize returns the PageSize field if non-nil, zero value otherwise.

### GetPageSizeOk

`func (o *DocumentRenderOptions) GetPageSizeOk() (*string, bool)`

GetPageSizeOk returns a tuple with the PageSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPageSize

`func (o *DocumentRenderOptions) SetPageSize(v string)`

SetPageSize sets PageSize field to given value.

### HasPageSize

`func (o *DocumentRenderOptions) HasPageSize() bool`

HasPageSize returns a boolean if a field has been set.

### GetExpiresIn

`func (o *DocumentRenderOptions) GetExpiresIn() int32`

GetExpiresIn returns the ExpiresIn field if non-nil, zero value otherwise.

### GetExpiresInOk

`func (o *DocumentRenderOptions) GetExpiresInOk() (*int32, bool)`

GetExpiresInOk returns a tuple with the ExpiresIn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresIn

`func (o *DocumentRenderOptions) SetExpiresIn(v int32)`

SetExpiresIn sets ExpiresIn field to given value.

### HasExpiresIn

`func (o *DocumentRenderOptions) HasExpiresIn() bool`

HasExpiresIn returns a boolean if a field has been set.

### GetFormat

`func (o *DocumentRenderOptions) GetFormat() string`

GetFormat returns the Format field if non-nil, zero value otherwise.

### GetFormatOk

`func (o *DocumentRenderOptions) GetFormatOk() (*string, bool)`

GetFormatOk returns a tuple with the Format field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFormat

`func (o *DocumentRenderOptions) SetFormat(v string)`

SetFormat sets Format field to given value.

### HasFormat

`func (o *DocumentRenderOptions) HasFormat() bool`

HasFormat returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


