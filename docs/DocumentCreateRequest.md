# DocumentCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DocumentType** | Pointer to **string** | Which kind of document: &#x60;invoice&#x60;, &#x60;credit_note&#x60;, &#x60;debit_note&#x60;, &#x60;quote&#x60;, &#x60;receipt&#x60;, &#x60;proforma&#x60;, &#x60;purchase_order&#x60; or &#x60;delivery_note&#x60;. Types differ in title, numbering and lifecycle, not in the shape of the data. | [optional] [default to "invoice"]
**Number** | Pointer to **NullableString** |  | [optional] 
**IssueDate** | **string** | The date the document is issued, &#x60;YYYY-MM-DD&#x60;. | 
**DueDate** | Pointer to **NullableString** |  | [optional] 
**Currency** | **string** | Three-letter ISO 4217 code, such as &#x60;USD&#x60; or &#x60;EUR&#x60;. Every amount on the document is in this currency. | 
**Locale** | Pointer to **NullableString** |  | [optional] 
**BusinessProfileId** | **string** | The &#x60;id&#x60; of the business profile to issue as (starts &#x60;biz_&#x60;): the seller printed on the document, or the buyer on a &#x60;purchase_order&#x60;, which you send to a supplier. An id not on your account is refused with 404. | 
**CustomerId** | **string** | The &#x60;id&#x60; of the stored customer the document is addressed to (starts &#x60;cus_&#x60;): the buyer printed on the document, with their billing address, or the supplier on a &#x60;purchase_order&#x60;. An id not on your account is refused with 404. | 
**SourceDocumentId** | Pointer to **NullableString** |  | [optional] 
**Reason** | Pointer to **NullableString** |  | [optional] 
**ShipTo** | Pointer to [**NullablePostalAddress**](PostalAddress.md) |  | [optional] 
**BuyerReference** | Pointer to **NullableString** |  | [optional] 
**TaxScheme** | Pointer to **NullableString** |  | [optional] 
**DeliveryDate** | Pointer to **NullableString** |  | [optional] 
**LineItems** | [**[]StandardLineItemInput**](StandardLineItemInput.md) | What is being billed, one entry per line: &#x60;name&#x60;, &#x60;quantity&#x60; and &#x60;unit_price&#x60; as decimal strings, with optional per-line taxes and discounts. Send prices only — every total is computed from these. | 
**Discounts** | Pointer to [**[]LineItemDiscountInput**](LineItemDiscountInput.md) | Discounts on the whole document, each &#x60;percentage&#x60; or a &#x60;fixed&#x60; amount. They reduce the taxable value, spread across the lines in proportion, before tax. A discount on one line goes on that line item instead. | [optional] 
**Shipping** | Pointer to [**NullableInvoiceShippingInput**](InvoiceShippingInput.md) |  | [optional] 
**Notes** | Pointer to [**[]InvoiceNoteInput**](InvoiceNoteInput.md) | Free-text notes printed on the document, such as a thank-you. | [optional] 
**Terms** | Pointer to [**[]InvoiceTermInput**](InvoiceTermInput.md) | Terms printed on the document, such as payment terms. | [optional] 
**CustomFields** | Pointer to [**[]InvoiceCustomFieldInput**](InvoiceCustomFieldInput.md) | Extra labelled values printed on the document, such as a PO number. | [optional] 
**Payment** | Pointer to [**NullableInvoicePaymentInput**](InvoicePaymentInput.md) |  | [optional] 
**Branding** | Pointer to [**NullableInvoiceBrandingInput**](InvoiceBrandingInput.md) |  | [optional] 
**BrandingProfileId** | Pointer to **NullableString** |  | [optional] 
**TemplateId** | Pointer to **NullableString** |  | [optional] 

## Methods

### NewDocumentCreateRequest

`func NewDocumentCreateRequest(issueDate string, currency string, businessProfileId string, customerId string, lineItems []StandardLineItemInput, ) *DocumentCreateRequest`

NewDocumentCreateRequest instantiates a new DocumentCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDocumentCreateRequestWithDefaults

`func NewDocumentCreateRequestWithDefaults() *DocumentCreateRequest`

NewDocumentCreateRequestWithDefaults instantiates a new DocumentCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDocumentType

`func (o *DocumentCreateRequest) GetDocumentType() string`

GetDocumentType returns the DocumentType field if non-nil, zero value otherwise.

### GetDocumentTypeOk

`func (o *DocumentCreateRequest) GetDocumentTypeOk() (*string, bool)`

GetDocumentTypeOk returns a tuple with the DocumentType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDocumentType

`func (o *DocumentCreateRequest) SetDocumentType(v string)`

SetDocumentType sets DocumentType field to given value.

### HasDocumentType

`func (o *DocumentCreateRequest) HasDocumentType() bool`

HasDocumentType returns a boolean if a field has been set.

### GetNumber

`func (o *DocumentCreateRequest) GetNumber() string`

GetNumber returns the Number field if non-nil, zero value otherwise.

### GetNumberOk

`func (o *DocumentCreateRequest) GetNumberOk() (*string, bool)`

GetNumberOk returns a tuple with the Number field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNumber

`func (o *DocumentCreateRequest) SetNumber(v string)`

SetNumber sets Number field to given value.

### HasNumber

`func (o *DocumentCreateRequest) HasNumber() bool`

HasNumber returns a boolean if a field has been set.

### SetNumberNil

`func (o *DocumentCreateRequest) SetNumberNil(b bool)`

 SetNumberNil sets the value for Number to be an explicit nil

### UnsetNumber
`func (o *DocumentCreateRequest) UnsetNumber()`

UnsetNumber ensures that no value is present for Number, not even an explicit nil
### GetIssueDate

`func (o *DocumentCreateRequest) GetIssueDate() string`

GetIssueDate returns the IssueDate field if non-nil, zero value otherwise.

### GetIssueDateOk

`func (o *DocumentCreateRequest) GetIssueDateOk() (*string, bool)`

GetIssueDateOk returns a tuple with the IssueDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIssueDate

`func (o *DocumentCreateRequest) SetIssueDate(v string)`

SetIssueDate sets IssueDate field to given value.


### GetDueDate

`func (o *DocumentCreateRequest) GetDueDate() string`

GetDueDate returns the DueDate field if non-nil, zero value otherwise.

### GetDueDateOk

`func (o *DocumentCreateRequest) GetDueDateOk() (*string, bool)`

GetDueDateOk returns a tuple with the DueDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDueDate

`func (o *DocumentCreateRequest) SetDueDate(v string)`

SetDueDate sets DueDate field to given value.

### HasDueDate

`func (o *DocumentCreateRequest) HasDueDate() bool`

HasDueDate returns a boolean if a field has been set.

### SetDueDateNil

`func (o *DocumentCreateRequest) SetDueDateNil(b bool)`

 SetDueDateNil sets the value for DueDate to be an explicit nil

### UnsetDueDate
`func (o *DocumentCreateRequest) UnsetDueDate()`

UnsetDueDate ensures that no value is present for DueDate, not even an explicit nil
### GetCurrency

`func (o *DocumentCreateRequest) GetCurrency() string`

GetCurrency returns the Currency field if non-nil, zero value otherwise.

### GetCurrencyOk

`func (o *DocumentCreateRequest) GetCurrencyOk() (*string, bool)`

GetCurrencyOk returns a tuple with the Currency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrency

`func (o *DocumentCreateRequest) SetCurrency(v string)`

SetCurrency sets Currency field to given value.


### GetLocale

`func (o *DocumentCreateRequest) GetLocale() string`

GetLocale returns the Locale field if non-nil, zero value otherwise.

### GetLocaleOk

`func (o *DocumentCreateRequest) GetLocaleOk() (*string, bool)`

GetLocaleOk returns a tuple with the Locale field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocale

`func (o *DocumentCreateRequest) SetLocale(v string)`

SetLocale sets Locale field to given value.

### HasLocale

`func (o *DocumentCreateRequest) HasLocale() bool`

HasLocale returns a boolean if a field has been set.

### SetLocaleNil

`func (o *DocumentCreateRequest) SetLocaleNil(b bool)`

 SetLocaleNil sets the value for Locale to be an explicit nil

### UnsetLocale
`func (o *DocumentCreateRequest) UnsetLocale()`

UnsetLocale ensures that no value is present for Locale, not even an explicit nil
### GetBusinessProfileId

`func (o *DocumentCreateRequest) GetBusinessProfileId() string`

GetBusinessProfileId returns the BusinessProfileId field if non-nil, zero value otherwise.

### GetBusinessProfileIdOk

`func (o *DocumentCreateRequest) GetBusinessProfileIdOk() (*string, bool)`

GetBusinessProfileIdOk returns a tuple with the BusinessProfileId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBusinessProfileId

`func (o *DocumentCreateRequest) SetBusinessProfileId(v string)`

SetBusinessProfileId sets BusinessProfileId field to given value.


### GetCustomerId

`func (o *DocumentCreateRequest) GetCustomerId() string`

GetCustomerId returns the CustomerId field if non-nil, zero value otherwise.

### GetCustomerIdOk

`func (o *DocumentCreateRequest) GetCustomerIdOk() (*string, bool)`

GetCustomerIdOk returns a tuple with the CustomerId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomerId

`func (o *DocumentCreateRequest) SetCustomerId(v string)`

SetCustomerId sets CustomerId field to given value.


### GetSourceDocumentId

`func (o *DocumentCreateRequest) GetSourceDocumentId() string`

GetSourceDocumentId returns the SourceDocumentId field if non-nil, zero value otherwise.

### GetSourceDocumentIdOk

`func (o *DocumentCreateRequest) GetSourceDocumentIdOk() (*string, bool)`

GetSourceDocumentIdOk returns a tuple with the SourceDocumentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceDocumentId

`func (o *DocumentCreateRequest) SetSourceDocumentId(v string)`

SetSourceDocumentId sets SourceDocumentId field to given value.

### HasSourceDocumentId

`func (o *DocumentCreateRequest) HasSourceDocumentId() bool`

HasSourceDocumentId returns a boolean if a field has been set.

### SetSourceDocumentIdNil

`func (o *DocumentCreateRequest) SetSourceDocumentIdNil(b bool)`

 SetSourceDocumentIdNil sets the value for SourceDocumentId to be an explicit nil

### UnsetSourceDocumentId
`func (o *DocumentCreateRequest) UnsetSourceDocumentId()`

UnsetSourceDocumentId ensures that no value is present for SourceDocumentId, not even an explicit nil
### GetReason

`func (o *DocumentCreateRequest) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *DocumentCreateRequest) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *DocumentCreateRequest) SetReason(v string)`

SetReason sets Reason field to given value.

### HasReason

`func (o *DocumentCreateRequest) HasReason() bool`

HasReason returns a boolean if a field has been set.

### SetReasonNil

`func (o *DocumentCreateRequest) SetReasonNil(b bool)`

 SetReasonNil sets the value for Reason to be an explicit nil

### UnsetReason
`func (o *DocumentCreateRequest) UnsetReason()`

UnsetReason ensures that no value is present for Reason, not even an explicit nil
### GetShipTo

`func (o *DocumentCreateRequest) GetShipTo() PostalAddress`

GetShipTo returns the ShipTo field if non-nil, zero value otherwise.

### GetShipToOk

`func (o *DocumentCreateRequest) GetShipToOk() (*PostalAddress, bool)`

GetShipToOk returns a tuple with the ShipTo field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetShipTo

`func (o *DocumentCreateRequest) SetShipTo(v PostalAddress)`

SetShipTo sets ShipTo field to given value.

### HasShipTo

`func (o *DocumentCreateRequest) HasShipTo() bool`

HasShipTo returns a boolean if a field has been set.

### SetShipToNil

`func (o *DocumentCreateRequest) SetShipToNil(b bool)`

 SetShipToNil sets the value for ShipTo to be an explicit nil

### UnsetShipTo
`func (o *DocumentCreateRequest) UnsetShipTo()`

UnsetShipTo ensures that no value is present for ShipTo, not even an explicit nil
### GetBuyerReference

`func (o *DocumentCreateRequest) GetBuyerReference() string`

GetBuyerReference returns the BuyerReference field if non-nil, zero value otherwise.

### GetBuyerReferenceOk

`func (o *DocumentCreateRequest) GetBuyerReferenceOk() (*string, bool)`

GetBuyerReferenceOk returns a tuple with the BuyerReference field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuyerReference

`func (o *DocumentCreateRequest) SetBuyerReference(v string)`

SetBuyerReference sets BuyerReference field to given value.

### HasBuyerReference

`func (o *DocumentCreateRequest) HasBuyerReference() bool`

HasBuyerReference returns a boolean if a field has been set.

### SetBuyerReferenceNil

`func (o *DocumentCreateRequest) SetBuyerReferenceNil(b bool)`

 SetBuyerReferenceNil sets the value for BuyerReference to be an explicit nil

### UnsetBuyerReference
`func (o *DocumentCreateRequest) UnsetBuyerReference()`

UnsetBuyerReference ensures that no value is present for BuyerReference, not even an explicit nil
### GetTaxScheme

`func (o *DocumentCreateRequest) GetTaxScheme() string`

GetTaxScheme returns the TaxScheme field if non-nil, zero value otherwise.

### GetTaxSchemeOk

`func (o *DocumentCreateRequest) GetTaxSchemeOk() (*string, bool)`

GetTaxSchemeOk returns a tuple with the TaxScheme field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTaxScheme

`func (o *DocumentCreateRequest) SetTaxScheme(v string)`

SetTaxScheme sets TaxScheme field to given value.

### HasTaxScheme

`func (o *DocumentCreateRequest) HasTaxScheme() bool`

HasTaxScheme returns a boolean if a field has been set.

### SetTaxSchemeNil

`func (o *DocumentCreateRequest) SetTaxSchemeNil(b bool)`

 SetTaxSchemeNil sets the value for TaxScheme to be an explicit nil

### UnsetTaxScheme
`func (o *DocumentCreateRequest) UnsetTaxScheme()`

UnsetTaxScheme ensures that no value is present for TaxScheme, not even an explicit nil
### GetDeliveryDate

`func (o *DocumentCreateRequest) GetDeliveryDate() string`

GetDeliveryDate returns the DeliveryDate field if non-nil, zero value otherwise.

### GetDeliveryDateOk

`func (o *DocumentCreateRequest) GetDeliveryDateOk() (*string, bool)`

GetDeliveryDateOk returns a tuple with the DeliveryDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeliveryDate

`func (o *DocumentCreateRequest) SetDeliveryDate(v string)`

SetDeliveryDate sets DeliveryDate field to given value.

### HasDeliveryDate

`func (o *DocumentCreateRequest) HasDeliveryDate() bool`

HasDeliveryDate returns a boolean if a field has been set.

### SetDeliveryDateNil

`func (o *DocumentCreateRequest) SetDeliveryDateNil(b bool)`

 SetDeliveryDateNil sets the value for DeliveryDate to be an explicit nil

### UnsetDeliveryDate
`func (o *DocumentCreateRequest) UnsetDeliveryDate()`

UnsetDeliveryDate ensures that no value is present for DeliveryDate, not even an explicit nil
### GetLineItems

`func (o *DocumentCreateRequest) GetLineItems() []StandardLineItemInput`

GetLineItems returns the LineItems field if non-nil, zero value otherwise.

### GetLineItemsOk

`func (o *DocumentCreateRequest) GetLineItemsOk() (*[]StandardLineItemInput, bool)`

GetLineItemsOk returns a tuple with the LineItems field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLineItems

`func (o *DocumentCreateRequest) SetLineItems(v []StandardLineItemInput)`

SetLineItems sets LineItems field to given value.


### GetDiscounts

`func (o *DocumentCreateRequest) GetDiscounts() []LineItemDiscountInput`

GetDiscounts returns the Discounts field if non-nil, zero value otherwise.

### GetDiscountsOk

`func (o *DocumentCreateRequest) GetDiscountsOk() (*[]LineItemDiscountInput, bool)`

GetDiscountsOk returns a tuple with the Discounts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDiscounts

`func (o *DocumentCreateRequest) SetDiscounts(v []LineItemDiscountInput)`

SetDiscounts sets Discounts field to given value.

### HasDiscounts

`func (o *DocumentCreateRequest) HasDiscounts() bool`

HasDiscounts returns a boolean if a field has been set.

### GetShipping

`func (o *DocumentCreateRequest) GetShipping() InvoiceShippingInput`

GetShipping returns the Shipping field if non-nil, zero value otherwise.

### GetShippingOk

`func (o *DocumentCreateRequest) GetShippingOk() (*InvoiceShippingInput, bool)`

GetShippingOk returns a tuple with the Shipping field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetShipping

`func (o *DocumentCreateRequest) SetShipping(v InvoiceShippingInput)`

SetShipping sets Shipping field to given value.

### HasShipping

`func (o *DocumentCreateRequest) HasShipping() bool`

HasShipping returns a boolean if a field has been set.

### SetShippingNil

`func (o *DocumentCreateRequest) SetShippingNil(b bool)`

 SetShippingNil sets the value for Shipping to be an explicit nil

### UnsetShipping
`func (o *DocumentCreateRequest) UnsetShipping()`

UnsetShipping ensures that no value is present for Shipping, not even an explicit nil
### GetNotes

`func (o *DocumentCreateRequest) GetNotes() []InvoiceNoteInput`

GetNotes returns the Notes field if non-nil, zero value otherwise.

### GetNotesOk

`func (o *DocumentCreateRequest) GetNotesOk() (*[]InvoiceNoteInput, bool)`

GetNotesOk returns a tuple with the Notes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNotes

`func (o *DocumentCreateRequest) SetNotes(v []InvoiceNoteInput)`

SetNotes sets Notes field to given value.

### HasNotes

`func (o *DocumentCreateRequest) HasNotes() bool`

HasNotes returns a boolean if a field has been set.

### GetTerms

`func (o *DocumentCreateRequest) GetTerms() []InvoiceTermInput`

GetTerms returns the Terms field if non-nil, zero value otherwise.

### GetTermsOk

`func (o *DocumentCreateRequest) GetTermsOk() (*[]InvoiceTermInput, bool)`

GetTermsOk returns a tuple with the Terms field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTerms

`func (o *DocumentCreateRequest) SetTerms(v []InvoiceTermInput)`

SetTerms sets Terms field to given value.

### HasTerms

`func (o *DocumentCreateRequest) HasTerms() bool`

HasTerms returns a boolean if a field has been set.

### GetCustomFields

`func (o *DocumentCreateRequest) GetCustomFields() []InvoiceCustomFieldInput`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *DocumentCreateRequest) GetCustomFieldsOk() (*[]InvoiceCustomFieldInput, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *DocumentCreateRequest) SetCustomFields(v []InvoiceCustomFieldInput)`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *DocumentCreateRequest) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.

### GetPayment

`func (o *DocumentCreateRequest) GetPayment() InvoicePaymentInput`

GetPayment returns the Payment field if non-nil, zero value otherwise.

### GetPaymentOk

`func (o *DocumentCreateRequest) GetPaymentOk() (*InvoicePaymentInput, bool)`

GetPaymentOk returns a tuple with the Payment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPayment

`func (o *DocumentCreateRequest) SetPayment(v InvoicePaymentInput)`

SetPayment sets Payment field to given value.

### HasPayment

`func (o *DocumentCreateRequest) HasPayment() bool`

HasPayment returns a boolean if a field has been set.

### SetPaymentNil

`func (o *DocumentCreateRequest) SetPaymentNil(b bool)`

 SetPaymentNil sets the value for Payment to be an explicit nil

### UnsetPayment
`func (o *DocumentCreateRequest) UnsetPayment()`

UnsetPayment ensures that no value is present for Payment, not even an explicit nil
### GetBranding

`func (o *DocumentCreateRequest) GetBranding() InvoiceBrandingInput`

GetBranding returns the Branding field if non-nil, zero value otherwise.

### GetBrandingOk

`func (o *DocumentCreateRequest) GetBrandingOk() (*InvoiceBrandingInput, bool)`

GetBrandingOk returns a tuple with the Branding field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBranding

`func (o *DocumentCreateRequest) SetBranding(v InvoiceBrandingInput)`

SetBranding sets Branding field to given value.

### HasBranding

`func (o *DocumentCreateRequest) HasBranding() bool`

HasBranding returns a boolean if a field has been set.

### SetBrandingNil

`func (o *DocumentCreateRequest) SetBrandingNil(b bool)`

 SetBrandingNil sets the value for Branding to be an explicit nil

### UnsetBranding
`func (o *DocumentCreateRequest) UnsetBranding()`

UnsetBranding ensures that no value is present for Branding, not even an explicit nil
### GetBrandingProfileId

`func (o *DocumentCreateRequest) GetBrandingProfileId() string`

GetBrandingProfileId returns the BrandingProfileId field if non-nil, zero value otherwise.

### GetBrandingProfileIdOk

`func (o *DocumentCreateRequest) GetBrandingProfileIdOk() (*string, bool)`

GetBrandingProfileIdOk returns a tuple with the BrandingProfileId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBrandingProfileId

`func (o *DocumentCreateRequest) SetBrandingProfileId(v string)`

SetBrandingProfileId sets BrandingProfileId field to given value.

### HasBrandingProfileId

`func (o *DocumentCreateRequest) HasBrandingProfileId() bool`

HasBrandingProfileId returns a boolean if a field has been set.

### SetBrandingProfileIdNil

`func (o *DocumentCreateRequest) SetBrandingProfileIdNil(b bool)`

 SetBrandingProfileIdNil sets the value for BrandingProfileId to be an explicit nil

### UnsetBrandingProfileId
`func (o *DocumentCreateRequest) UnsetBrandingProfileId()`

UnsetBrandingProfileId ensures that no value is present for BrandingProfileId, not even an explicit nil
### GetTemplateId

`func (o *DocumentCreateRequest) GetTemplateId() string`

GetTemplateId returns the TemplateId field if non-nil, zero value otherwise.

### GetTemplateIdOk

`func (o *DocumentCreateRequest) GetTemplateIdOk() (*string, bool)`

GetTemplateIdOk returns a tuple with the TemplateId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTemplateId

`func (o *DocumentCreateRequest) SetTemplateId(v string)`

SetTemplateId sets TemplateId field to given value.

### HasTemplateId

`func (o *DocumentCreateRequest) HasTemplateId() bool`

HasTemplateId returns a boolean if a field has been set.

### SetTemplateIdNil

`func (o *DocumentCreateRequest) SetTemplateIdNil(b bool)`

 SetTemplateIdNil sets the value for TemplateId to be an explicit nil

### UnsetTemplateId
`func (o *DocumentCreateRequest) UnsetTemplateId()`

UnsetTemplateId ensures that no value is present for TemplateId, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


