# TemplateSummary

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

## Methods

### NewTemplateSummary

`func NewTemplateSummary(templateId string, name string, description string, category string, colors []string, tags []string, previewUrl string, thumbnailUrl string, ) *TemplateSummary`

NewTemplateSummary instantiates a new TemplateSummary object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTemplateSummaryWithDefaults

`func NewTemplateSummaryWithDefaults() *TemplateSummary`

NewTemplateSummaryWithDefaults instantiates a new TemplateSummary object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTemplateId

`func (o *TemplateSummary) GetTemplateId() string`

GetTemplateId returns the TemplateId field if non-nil, zero value otherwise.

### GetTemplateIdOk

`func (o *TemplateSummary) GetTemplateIdOk() (*string, bool)`

GetTemplateIdOk returns a tuple with the TemplateId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTemplateId

`func (o *TemplateSummary) SetTemplateId(v string)`

SetTemplateId sets TemplateId field to given value.


### GetName

`func (o *TemplateSummary) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *TemplateSummary) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *TemplateSummary) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *TemplateSummary) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *TemplateSummary) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *TemplateSummary) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetCategory

`func (o *TemplateSummary) GetCategory() string`

GetCategory returns the Category field if non-nil, zero value otherwise.

### GetCategoryOk

`func (o *TemplateSummary) GetCategoryOk() (*string, bool)`

GetCategoryOk returns a tuple with the Category field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategory

`func (o *TemplateSummary) SetCategory(v string)`

SetCategory sets Category field to given value.


### GetColors

`func (o *TemplateSummary) GetColors() []string`

GetColors returns the Colors field if non-nil, zero value otherwise.

### GetColorsOk

`func (o *TemplateSummary) GetColorsOk() (*[]string, bool)`

GetColorsOk returns a tuple with the Colors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetColors

`func (o *TemplateSummary) SetColors(v []string)`

SetColors sets Colors field to given value.


### GetTags

`func (o *TemplateSummary) GetTags() []string`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *TemplateSummary) GetTagsOk() (*[]string, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *TemplateSummary) SetTags(v []string)`

SetTags sets Tags field to given value.


### GetPreviewUrl

`func (o *TemplateSummary) GetPreviewUrl() string`

GetPreviewUrl returns the PreviewUrl field if non-nil, zero value otherwise.

### GetPreviewUrlOk

`func (o *TemplateSummary) GetPreviewUrlOk() (*string, bool)`

GetPreviewUrlOk returns a tuple with the PreviewUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreviewUrl

`func (o *TemplateSummary) SetPreviewUrl(v string)`

SetPreviewUrl sets PreviewUrl field to given value.


### GetThumbnailUrl

`func (o *TemplateSummary) GetThumbnailUrl() string`

GetThumbnailUrl returns the ThumbnailUrl field if non-nil, zero value otherwise.

### GetThumbnailUrlOk

`func (o *TemplateSummary) GetThumbnailUrlOk() (*string, bool)`

GetThumbnailUrlOk returns a tuple with the ThumbnailUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThumbnailUrl

`func (o *TemplateSummary) SetThumbnailUrl(v string)`

SetThumbnailUrl sets ThumbnailUrl field to given value.


### GetDocumentType

`func (o *TemplateSummary) GetDocumentType() string`

GetDocumentType returns the DocumentType field if non-nil, zero value otherwise.

### GetDocumentTypeOk

`func (o *TemplateSummary) GetDocumentTypeOk() (*string, bool)`

GetDocumentTypeOk returns a tuple with the DocumentType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDocumentType

`func (o *TemplateSummary) SetDocumentType(v string)`

SetDocumentType sets DocumentType field to given value.

### HasDocumentType

`func (o *TemplateSummary) HasDocumentType() bool`

HasDocumentType returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


