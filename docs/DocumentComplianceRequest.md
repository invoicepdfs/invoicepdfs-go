# DocumentComplianceRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DocumentType** | Pointer to **string** | Which kind of document: &#x60;invoice&#x60;, &#x60;credit_note&#x60;, &#x60;debit_note&#x60;, &#x60;quote&#x60;, &#x60;receipt&#x60;, &#x60;proforma&#x60;, &#x60;purchase_order&#x60; or &#x60;delivery_note&#x60;. Types differ in title and labels, not in the shape of &#x60;data&#x60;. | [optional] [default to "invoice"]
**SchemaVersion** | Pointer to **string** | Accepted for compatibility and changes nothing: &#x60;1.0&#x60; is the only version. | [optional] [default to "1.0"]
**Data** | [**DocumentInvoiceDataInput**](DocumentInvoiceDataInput.md) |  | 
**Profile** | **string** | Which ruleset to hold the document to, one of: &#x60;factur_x_en16931&#x60; (Factur-X / ZUGFeRD (EN 16931 profile)); &#x60;peppol_bis_billing_3&#x60; (Peppol BIS Billing 3.0); &#x60;xrechnung_ubl&#x60; (XRechnung 3.0 (UBL)); &#x60;xrechnung_cii&#x60; (XRechnung 3.0 (CII)). Rulesets differ: a document valid under one can be rejected by another, so there is no default. The XML syntax follows from it. | 

## Methods

### NewDocumentComplianceRequest

`func NewDocumentComplianceRequest(data DocumentInvoiceDataInput, profile string, ) *DocumentComplianceRequest`

NewDocumentComplianceRequest instantiates a new DocumentComplianceRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDocumentComplianceRequestWithDefaults

`func NewDocumentComplianceRequestWithDefaults() *DocumentComplianceRequest`

NewDocumentComplianceRequestWithDefaults instantiates a new DocumentComplianceRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDocumentType

`func (o *DocumentComplianceRequest) GetDocumentType() string`

GetDocumentType returns the DocumentType field if non-nil, zero value otherwise.

### GetDocumentTypeOk

`func (o *DocumentComplianceRequest) GetDocumentTypeOk() (*string, bool)`

GetDocumentTypeOk returns a tuple with the DocumentType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDocumentType

`func (o *DocumentComplianceRequest) SetDocumentType(v string)`

SetDocumentType sets DocumentType field to given value.

### HasDocumentType

`func (o *DocumentComplianceRequest) HasDocumentType() bool`

HasDocumentType returns a boolean if a field has been set.

### GetSchemaVersion

`func (o *DocumentComplianceRequest) GetSchemaVersion() string`

GetSchemaVersion returns the SchemaVersion field if non-nil, zero value otherwise.

### GetSchemaVersionOk

`func (o *DocumentComplianceRequest) GetSchemaVersionOk() (*string, bool)`

GetSchemaVersionOk returns a tuple with the SchemaVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSchemaVersion

`func (o *DocumentComplianceRequest) SetSchemaVersion(v string)`

SetSchemaVersion sets SchemaVersion field to given value.

### HasSchemaVersion

`func (o *DocumentComplianceRequest) HasSchemaVersion() bool`

HasSchemaVersion returns a boolean if a field has been set.

### GetData

`func (o *DocumentComplianceRequest) GetData() DocumentInvoiceDataInput`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *DocumentComplianceRequest) GetDataOk() (*DocumentInvoiceDataInput, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *DocumentComplianceRequest) SetData(v DocumentInvoiceDataInput)`

SetData sets Data field to given value.


### GetProfile

`func (o *DocumentComplianceRequest) GetProfile() string`

GetProfile returns the Profile field if non-nil, zero value otherwise.

### GetProfileOk

`func (o *DocumentComplianceRequest) GetProfileOk() (*string, bool)`

GetProfileOk returns a tuple with the Profile field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfile

`func (o *DocumentComplianceRequest) SetProfile(v string)`

SetProfile sets Profile field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


