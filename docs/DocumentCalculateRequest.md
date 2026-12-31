# DocumentCalculateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DocumentType** | Pointer to **string** | Which kind of document: &#x60;invoice&#x60;, &#x60;credit_note&#x60;, &#x60;debit_note&#x60;, &#x60;quote&#x60;, &#x60;receipt&#x60;, &#x60;proforma&#x60;, &#x60;purchase_order&#x60; or &#x60;delivery_note&#x60;. Types differ in title and labels, not in the shape of &#x60;data&#x60;. | [optional] [default to "invoice"]
**SchemaVersion** | Pointer to **string** | Accepted for compatibility and changes nothing: &#x60;1.0&#x60; is the only version. | [optional] [default to "1.0"]
**Data** | [**DocumentInvoiceDataInput**](DocumentInvoiceDataInput.md) |  | 

## Methods

### NewDocumentCalculateRequest

`func NewDocumentCalculateRequest(data DocumentInvoiceDataInput, ) *DocumentCalculateRequest`

NewDocumentCalculateRequest instantiates a new DocumentCalculateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDocumentCalculateRequestWithDefaults

`func NewDocumentCalculateRequestWithDefaults() *DocumentCalculateRequest`

NewDocumentCalculateRequestWithDefaults instantiates a new DocumentCalculateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDocumentType

`func (o *DocumentCalculateRequest) GetDocumentType() string`

GetDocumentType returns the DocumentType field if non-nil, zero value otherwise.

### GetDocumentTypeOk

`func (o *DocumentCalculateRequest) GetDocumentTypeOk() (*string, bool)`

GetDocumentTypeOk returns a tuple with the DocumentType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDocumentType

`func (o *DocumentCalculateRequest) SetDocumentType(v string)`

SetDocumentType sets DocumentType field to given value.

### HasDocumentType

`func (o *DocumentCalculateRequest) HasDocumentType() bool`

HasDocumentType returns a boolean if a field has been set.

### GetSchemaVersion

`func (o *DocumentCalculateRequest) GetSchemaVersion() string`

GetSchemaVersion returns the SchemaVersion field if non-nil, zero value otherwise.

### GetSchemaVersionOk

`func (o *DocumentCalculateRequest) GetSchemaVersionOk() (*string, bool)`

GetSchemaVersionOk returns a tuple with the SchemaVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSchemaVersion

`func (o *DocumentCalculateRequest) SetSchemaVersion(v string)`

SetSchemaVersion sets SchemaVersion field to given value.

### HasSchemaVersion

`func (o *DocumentCalculateRequest) HasSchemaVersion() bool`

HasSchemaVersion returns a boolean if a field has been set.

### GetData

`func (o *DocumentCalculateRequest) GetData() DocumentInvoiceDataInput`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *DocumentCalculateRequest) GetDataOk() (*DocumentInvoiceDataInput, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *DocumentCalculateRequest) SetData(v DocumentInvoiceDataInput)`

SetData sets Data field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


