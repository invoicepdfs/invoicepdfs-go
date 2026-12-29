# TemplateDetail

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**TemplateId** | **string** |  | 
**Name** | **string** |  | 
**Description** | **string** | What the design looks like, in one line. | 
**Category** | **string** | &#x60;basic&#x60; is plain on white paper; &#x60;colorful&#x60; has tinted paper or filled areas. | 
**Colors** | **[]string** | The colours it shows, the main one first. | 
**Tags** | **[]string** | Its typeface and layout, such as &#x60;serif&#x60;, &#x60;striped rows&#x60; or &#x60;side column&#x60;. | 
**PreviewUrl** | **string** | A picture of a sample invoice in this design (WebP, 1000 pixels wide). Public. | 
**ThumbnailUrl** | **string** | The same picture, 400 pixels wide. Public. | 
**DocumentType** | Pointer to **string** |  | [optional] [default to "invoice"]
**Engine** | Pointer to **string** |  | [optional] [default to "html-css"]
**Config** | [**TemplateConfig**](TemplateConfig.md) |  | 

## Methods

### NewTemplateDetail

`func NewTemplateDetail(templateId string, name string, description string, category string, colors []string, tags []string, previewUrl string, thumbnailUrl string, config TemplateConfig, ) *TemplateDetail`

NewTemplateDetail instantiates a new TemplateDetail object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTemplateDetailWithDefaults

`func NewTemplateDetailWithDefaults() *TemplateDetail`

NewTemplateDetailWithDefaults instantiates a new TemplateDetail object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTemplateId

`func (o *TemplateDetail) GetTemplateId() string`

GetTemplateId returns the TemplateId field if non-nil, zero value otherwise.

### GetTemplateIdOk

`func (o *TemplateDetail) GetTemplateIdOk() (*string, bool)`

GetTemplateIdOk returns a tuple with the TemplateId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTemplateId

`func (o *TemplateDetail) SetTemplateId(v string)`

SetTemplateId sets TemplateId field to given value.


### GetName

`func (o *TemplateDetail) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *TemplateDetail) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *TemplateDetail) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *TemplateDetail) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *TemplateDetail) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *TemplateDetail) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetCategory

`func (o *TemplateDetail) GetCategory() string`

GetCategory returns the Category field if non-nil, zero value otherwise.

### GetCategoryOk

`func (o *TemplateDetail) GetCategoryOk() (*string, bool)`

GetCategoryOk returns a tuple with the Category field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategory

`func (o *TemplateDetail) SetCategory(v string)`

SetCategory sets Category field to given value.


### GetColors

`func (o *TemplateDetail) GetColors() []string`

GetColors returns the Colors field if non-nil, zero value otherwise.

### GetColorsOk

`func (o *TemplateDetail) GetColorsOk() (*[]string, bool)`

GetColorsOk returns a tuple with the Colors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetColors

`func (o *TemplateDetail) SetColors(v []string)`

SetColors sets Colors field to given value.


### GetTags

`func (o *TemplateDetail) GetTags() []string`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *TemplateDetail) GetTagsOk() (*[]string, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *TemplateDetail) SetTags(v []string)`

SetTags sets Tags field to given value.


### GetPreviewUrl

`func (o *TemplateDetail) GetPreviewUrl() string`

GetPreviewUrl returns the PreviewUrl field if non-nil, zero value otherwise.

### GetPreviewUrlOk

`func (o *TemplateDetail) GetPreviewUrlOk() (*string, bool)`

GetPreviewUrlOk returns a tuple with the PreviewUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreviewUrl

`func (o *TemplateDetail) SetPreviewUrl(v string)`

SetPreviewUrl sets PreviewUrl field to given value.


### GetThumbnailUrl

`func (o *TemplateDetail) GetThumbnailUrl() string`

GetThumbnailUrl returns the ThumbnailUrl field if non-nil, zero value otherwise.

### GetThumbnailUrlOk

`func (o *TemplateDetail) GetThumbnailUrlOk() (*string, bool)`

GetThumbnailUrlOk returns a tuple with the ThumbnailUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThumbnailUrl

`func (o *TemplateDetail) SetThumbnailUrl(v string)`

SetThumbnailUrl sets ThumbnailUrl field to given value.


### GetDocumentType

`func (o *TemplateDetail) GetDocumentType() string`

GetDocumentType returns the DocumentType field if non-nil, zero value otherwise.

### GetDocumentTypeOk

`func (o *TemplateDetail) GetDocumentTypeOk() (*string, bool)`

GetDocumentTypeOk returns a tuple with the DocumentType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDocumentType

`func (o *TemplateDetail) SetDocumentType(v string)`

SetDocumentType sets DocumentType field to given value.

### HasDocumentType

`func (o *TemplateDetail) HasDocumentType() bool`

HasDocumentType returns a boolean if a field has been set.

### GetEngine

`func (o *TemplateDetail) GetEngine() string`

GetEngine returns the Engine field if non-nil, zero value otherwise.

### GetEngineOk

`func (o *TemplateDetail) GetEngineOk() (*string, bool)`

GetEngineOk returns a tuple with the Engine field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEngine

`func (o *TemplateDetail) SetEngine(v string)`

SetEngine sets Engine field to given value.

### HasEngine

`func (o *TemplateDetail) HasEngine() bool`

HasEngine returns a boolean if a field has been set.

### GetConfig

`func (o *TemplateDetail) GetConfig() TemplateConfig`

GetConfig returns the Config field if non-nil, zero value otherwise.

### GetConfigOk

`func (o *TemplateDetail) GetConfigOk() (*TemplateConfig, bool)`

GetConfigOk returns a tuple with the Config field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfig

`func (o *TemplateDetail) SetConfig(v TemplateConfig)`

SetConfig sets Config field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


