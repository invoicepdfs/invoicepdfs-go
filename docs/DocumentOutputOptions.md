# DocumentOutputOptions

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Format** | Pointer to **string** | &#x60;pdf&#x60; for a plain PDF. &#x60;facturx_pdf&#x60; embeds the EN 16931 CII XML in a PDF/A-3 (Factur-X / ZUGFeRD); only invoices and credit notes can be hybrid, and the document must pass the e-invoicing rules. | [optional] [default to "pdf"]
**Delivery** | Pointer to **string** | &#x60;url&#x60; answers with JSON carrying a signed &#x60;download_url&#x60;. &#x60;binary&#x60; answers with the PDF bytes themselves; it cannot be combined with &#x60;async&#x60; mode. | [optional] [default to "url"]
**Mode** | Pointer to **string** | &#x60;sync&#x60; renders inside the request and answers with the finished document. &#x60;async&#x60; returns &#x60;202&#x60; with a &#x60;queued&#x60; render a worker picks up; follow it with &#x60;GET /renders/{id}&#x60;. Use it for bursts — rendering is CPU-bound, so a hundred at once queue behind each other whichever mode you ask for, and only one of the two holds a connection open while they do. | [optional] [default to "sync"]
**ExpiresIn** | Pointer to **int32** | How long the render stays downloadable, in seconds (1 minute to 7 days). It is also the lifetime of the signature in &#x60;download_url&#x60;, which is why it is bounded: an unbounded value meant an unbounded grant. A value below the floor used to be accepted and produced a render that had already expired. | [optional] [default to 3600]

## Methods

### NewDocumentOutputOptions

`func NewDocumentOutputOptions() *DocumentOutputOptions`

NewDocumentOutputOptions instantiates a new DocumentOutputOptions object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDocumentOutputOptionsWithDefaults

`func NewDocumentOutputOptionsWithDefaults() *DocumentOutputOptions`

NewDocumentOutputOptionsWithDefaults instantiates a new DocumentOutputOptions object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFormat

`func (o *DocumentOutputOptions) GetFormat() string`

GetFormat returns the Format field if non-nil, zero value otherwise.

### GetFormatOk

`func (o *DocumentOutputOptions) GetFormatOk() (*string, bool)`

GetFormatOk returns a tuple with the Format field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFormat

`func (o *DocumentOutputOptions) SetFormat(v string)`

SetFormat sets Format field to given value.

### HasFormat

`func (o *DocumentOutputOptions) HasFormat() bool`

HasFormat returns a boolean if a field has been set.

### GetDelivery

`func (o *DocumentOutputOptions) GetDelivery() string`

GetDelivery returns the Delivery field if non-nil, zero value otherwise.

### GetDeliveryOk

`func (o *DocumentOutputOptions) GetDeliveryOk() (*string, bool)`

GetDeliveryOk returns a tuple with the Delivery field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDelivery

`func (o *DocumentOutputOptions) SetDelivery(v string)`

SetDelivery sets Delivery field to given value.

### HasDelivery

`func (o *DocumentOutputOptions) HasDelivery() bool`

HasDelivery returns a boolean if a field has been set.

### GetMode

`func (o *DocumentOutputOptions) GetMode() string`

GetMode returns the Mode field if non-nil, zero value otherwise.

### GetModeOk

`func (o *DocumentOutputOptions) GetModeOk() (*string, bool)`

GetModeOk returns a tuple with the Mode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMode

`func (o *DocumentOutputOptions) SetMode(v string)`

SetMode sets Mode field to given value.

### HasMode

`func (o *DocumentOutputOptions) HasMode() bool`

HasMode returns a boolean if a field has been set.

### GetExpiresIn

`func (o *DocumentOutputOptions) GetExpiresIn() int32`

GetExpiresIn returns the ExpiresIn field if non-nil, zero value otherwise.

### GetExpiresInOk

`func (o *DocumentOutputOptions) GetExpiresInOk() (*int32, bool)`

GetExpiresInOk returns a tuple with the ExpiresIn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresIn

`func (o *DocumentOutputOptions) SetExpiresIn(v int32)`

SetExpiresIn sets ExpiresIn field to given value.

### HasExpiresIn

`func (o *DocumentOutputOptions) HasExpiresIn() bool`

HasExpiresIn returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


