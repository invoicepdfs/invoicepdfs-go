# DocumentRenderRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DocumentType** | Pointer to **string** | Which kind of document: &#x60;invoice&#x60;, &#x60;credit_note&#x60;, &#x60;debit_note&#x60;, &#x60;quote&#x60;, &#x60;receipt&#x60;, &#x60;proforma&#x60;, &#x60;purchase_order&#x60; or &#x60;delivery_note&#x60;. Types differ in title and labels, not in the shape of &#x60;data&#x60;. | [optional] [default to "invoice"]
**SchemaVersion** | Pointer to **string** | Accepted for compatibility and changes nothing: &#x60;1.0&#x60; is the only version. | [optional] [default to "1.0"]
**Data** | [**DocumentInvoiceDataInput**](DocumentInvoiceDataInput.md) |  | 
**Template** | [**DocumentTemplateRef**](DocumentTemplateRef.md) |  | 
**Output** | Pointer to [**DocumentOutputOptions**](DocumentOutputOptions.md) |  | [optional] 

## Methods

### NewDocumentRenderRequest

`func NewDocumentRenderRequest(data DocumentInvoiceDataInput, template DocumentTemplateRef, ) *DocumentRenderRequest`

NewDocumentRenderRequest instantiates a new DocumentRenderRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDocumentRenderRequestWithDefaults

`func NewDocumentRenderRequestWithDefaults() *DocumentRenderRequest`

NewDocumentRenderRequestWithDefaults instantiates a new DocumentRenderRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDocumentType

`func (o *DocumentRenderRequest) GetDocumentType() string`

GetDocumentType returns the DocumentType field if non-nil, zero value otherwise.

### GetDocumentTypeOk

`func (o *DocumentRenderRequest) GetDocumentTypeOk() (*string, bool)`

GetDocumentTypeOk returns a tuple with the DocumentType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDocumentType

`func (o *DocumentRenderRequest) SetDocumentType(v string)`

SetDocumentType sets DocumentType field to given value.

### HasDocumentType

`func (o *DocumentRenderRequest) HasDocumentType() bool`

HasDocumentType returns a boolean if a field has been set.

### GetSchemaVersion

`func (o *DocumentRenderRequest) GetSchemaVersion() string`

GetSchemaVersion returns the SchemaVersion field if non-nil, zero value otherwise.

### GetSchemaVersionOk

`func (o *DocumentRenderRequest) GetSchemaVersionOk() (*string, bool)`

GetSchemaVersionOk returns a tuple with the SchemaVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSchemaVersion

`func (o *DocumentRenderRequest) SetSchemaVersion(v string)`

SetSchemaVersion sets SchemaVersion field to given value.

### HasSchemaVersion

`func (o *DocumentRenderRequest) HasSchemaVersion() bool`

HasSchemaVersion returns a boolean if a field has been set.

### GetData

`func (o *DocumentRenderRequest) GetData() DocumentInvoiceDataInput`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *DocumentRenderRequest) GetDataOk() (*DocumentInvoiceDataInput, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *DocumentRenderRequest) SetData(v DocumentInvoiceDataInput)`

SetData sets Data field to given value.


### GetTemplate

`func (o *DocumentRenderRequest) GetTemplate() DocumentTemplateRef`

GetTemplate returns the Template field if non-nil, zero value otherwise.

### GetTemplateOk

`func (o *DocumentRenderRequest) GetTemplateOk() (*DocumentTemplateRef, bool)`

GetTemplateOk returns a tuple with the Template field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTemplate

`func (o *DocumentRenderRequest) SetTemplate(v DocumentTemplateRef)`

SetTemplate sets Template field to given value.


### GetOutput

`func (o *DocumentRenderRequest) GetOutput() DocumentOutputOptions`

GetOutput returns the Output field if non-nil, zero value otherwise.

### GetOutputOk

`func (o *DocumentRenderRequest) GetOutputOk() (*DocumentOutputOptions, bool)`

GetOutputOk returns a tuple with the Output field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOutput

`func (o *DocumentRenderRequest) SetOutput(v DocumentOutputOptions)`

SetOutput sets Output field to given value.

### HasOutput

`func (o *DocumentRenderRequest) HasOutput() bool`

HasOutput returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


