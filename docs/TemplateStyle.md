# TemplateStyle

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**HeadingFont** | Pointer to **NullableString** |  | [optional] 
**Palette** | Pointer to **NullableString** |  | [optional] 
**PageColor** | Pointer to **NullableString** |  | [optional] 
**PanelColor** | Pointer to **NullableString** |  | [optional] 
**HeaderColor** | Pointer to **NullableString** |  | [optional] 
**FooterColor** | Pointer to **NullableString** |  | [optional] 
**StripeColors** | Pointer to **[]string** |  | [optional] 
**Header** | Pointer to **NullableString** |  | [optional] 
**Footer** | Pointer to **NullableString** |  | [optional] 
**Parties** | Pointer to **NullableString** |  | [optional] 
**Title** | Pointer to **NullableString** |  | [optional] 
**TitleSide** | Pointer to **NullableString** |  | [optional] 
**Table** | Pointer to **NullableString** |  | [optional] 
**Total** | Pointer to **NullableString** |  | [optional] 
**Corners** | Pointer to **NullableString** |  | [optional] 
**Density** | Pointer to **NullableString** |  | [optional] 
**DateFormat** | Pointer to **NullableString** |  | [optional] 
**GroupThousands** | Pointer to **NullableBool** |  | [optional] 

## Methods

### NewTemplateStyle

`func NewTemplateStyle() *TemplateStyle`

NewTemplateStyle instantiates a new TemplateStyle object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTemplateStyleWithDefaults

`func NewTemplateStyleWithDefaults() *TemplateStyle`

NewTemplateStyleWithDefaults instantiates a new TemplateStyle object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetHeadingFont

`func (o *TemplateStyle) GetHeadingFont() string`

GetHeadingFont returns the HeadingFont field if non-nil, zero value otherwise.

### GetHeadingFontOk

`func (o *TemplateStyle) GetHeadingFontOk() (*string, bool)`

GetHeadingFontOk returns a tuple with the HeadingFont field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeadingFont

`func (o *TemplateStyle) SetHeadingFont(v string)`

SetHeadingFont sets HeadingFont field to given value.

### HasHeadingFont

`func (o *TemplateStyle) HasHeadingFont() bool`

HasHeadingFont returns a boolean if a field has been set.

### SetHeadingFontNil

`func (o *TemplateStyle) SetHeadingFontNil(b bool)`

 SetHeadingFontNil sets the value for HeadingFont to be an explicit nil

### UnsetHeadingFont
`func (o *TemplateStyle) UnsetHeadingFont()`

UnsetHeadingFont ensures that no value is present for HeadingFont, not even an explicit nil
### GetPalette

`func (o *TemplateStyle) GetPalette() string`

GetPalette returns the Palette field if non-nil, zero value otherwise.

### GetPaletteOk

`func (o *TemplateStyle) GetPaletteOk() (*string, bool)`

GetPaletteOk returns a tuple with the Palette field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPalette

`func (o *TemplateStyle) SetPalette(v string)`

SetPalette sets Palette field to given value.

### HasPalette

`func (o *TemplateStyle) HasPalette() bool`

HasPalette returns a boolean if a field has been set.

### SetPaletteNil

`func (o *TemplateStyle) SetPaletteNil(b bool)`

 SetPaletteNil sets the value for Palette to be an explicit nil

### UnsetPalette
`func (o *TemplateStyle) UnsetPalette()`

UnsetPalette ensures that no value is present for Palette, not even an explicit nil
### GetPageColor

`func (o *TemplateStyle) GetPageColor() string`

GetPageColor returns the PageColor field if non-nil, zero value otherwise.

### GetPageColorOk

`func (o *TemplateStyle) GetPageColorOk() (*string, bool)`

GetPageColorOk returns a tuple with the PageColor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPageColor

`func (o *TemplateStyle) SetPageColor(v string)`

SetPageColor sets PageColor field to given value.

### HasPageColor

`func (o *TemplateStyle) HasPageColor() bool`

HasPageColor returns a boolean if a field has been set.

### SetPageColorNil

`func (o *TemplateStyle) SetPageColorNil(b bool)`

 SetPageColorNil sets the value for PageColor to be an explicit nil

### UnsetPageColor
`func (o *TemplateStyle) UnsetPageColor()`

UnsetPageColor ensures that no value is present for PageColor, not even an explicit nil
### GetPanelColor

`func (o *TemplateStyle) GetPanelColor() string`

GetPanelColor returns the PanelColor field if non-nil, zero value otherwise.

### GetPanelColorOk

`func (o *TemplateStyle) GetPanelColorOk() (*string, bool)`

GetPanelColorOk returns a tuple with the PanelColor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPanelColor

`func (o *TemplateStyle) SetPanelColor(v string)`

SetPanelColor sets PanelColor field to given value.

### HasPanelColor

`func (o *TemplateStyle) HasPanelColor() bool`

HasPanelColor returns a boolean if a field has been set.

### SetPanelColorNil

`func (o *TemplateStyle) SetPanelColorNil(b bool)`

 SetPanelColorNil sets the value for PanelColor to be an explicit nil

### UnsetPanelColor
`func (o *TemplateStyle) UnsetPanelColor()`

UnsetPanelColor ensures that no value is present for PanelColor, not even an explicit nil
### GetHeaderColor

`func (o *TemplateStyle) GetHeaderColor() string`

GetHeaderColor returns the HeaderColor field if non-nil, zero value otherwise.

### GetHeaderColorOk

`func (o *TemplateStyle) GetHeaderColorOk() (*string, bool)`

GetHeaderColorOk returns a tuple with the HeaderColor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeaderColor

`func (o *TemplateStyle) SetHeaderColor(v string)`

SetHeaderColor sets HeaderColor field to given value.

### HasHeaderColor

`func (o *TemplateStyle) HasHeaderColor() bool`

HasHeaderColor returns a boolean if a field has been set.

### SetHeaderColorNil

`func (o *TemplateStyle) SetHeaderColorNil(b bool)`

 SetHeaderColorNil sets the value for HeaderColor to be an explicit nil

### UnsetHeaderColor
`func (o *TemplateStyle) UnsetHeaderColor()`

UnsetHeaderColor ensures that no value is present for HeaderColor, not even an explicit nil
### GetFooterColor

`func (o *TemplateStyle) GetFooterColor() string`

GetFooterColor returns the FooterColor field if non-nil, zero value otherwise.

### GetFooterColorOk

`func (o *TemplateStyle) GetFooterColorOk() (*string, bool)`

GetFooterColorOk returns a tuple with the FooterColor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFooterColor

`func (o *TemplateStyle) SetFooterColor(v string)`

SetFooterColor sets FooterColor field to given value.

### HasFooterColor

`func (o *TemplateStyle) HasFooterColor() bool`

HasFooterColor returns a boolean if a field has been set.

### SetFooterColorNil

`func (o *TemplateStyle) SetFooterColorNil(b bool)`

 SetFooterColorNil sets the value for FooterColor to be an explicit nil

### UnsetFooterColor
`func (o *TemplateStyle) UnsetFooterColor()`

UnsetFooterColor ensures that no value is present for FooterColor, not even an explicit nil
### GetStripeColors

`func (o *TemplateStyle) GetStripeColors() []string`

GetStripeColors returns the StripeColors field if non-nil, zero value otherwise.

### GetStripeColorsOk

`func (o *TemplateStyle) GetStripeColorsOk() (*[]string, bool)`

GetStripeColorsOk returns a tuple with the StripeColors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStripeColors

`func (o *TemplateStyle) SetStripeColors(v []string)`

SetStripeColors sets StripeColors field to given value.

### HasStripeColors

`func (o *TemplateStyle) HasStripeColors() bool`

HasStripeColors returns a boolean if a field has been set.

### SetStripeColorsNil

`func (o *TemplateStyle) SetStripeColorsNil(b bool)`

 SetStripeColorsNil sets the value for StripeColors to be an explicit nil

### UnsetStripeColors
`func (o *TemplateStyle) UnsetStripeColors()`

UnsetStripeColors ensures that no value is present for StripeColors, not even an explicit nil
### GetHeader

`func (o *TemplateStyle) GetHeader() string`

GetHeader returns the Header field if non-nil, zero value otherwise.

### GetHeaderOk

`func (o *TemplateStyle) GetHeaderOk() (*string, bool)`

GetHeaderOk returns a tuple with the Header field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeader

`func (o *TemplateStyle) SetHeader(v string)`

SetHeader sets Header field to given value.

### HasHeader

`func (o *TemplateStyle) HasHeader() bool`

HasHeader returns a boolean if a field has been set.

### SetHeaderNil

`func (o *TemplateStyle) SetHeaderNil(b bool)`

 SetHeaderNil sets the value for Header to be an explicit nil

### UnsetHeader
`func (o *TemplateStyle) UnsetHeader()`

UnsetHeader ensures that no value is present for Header, not even an explicit nil
### GetFooter

`func (o *TemplateStyle) GetFooter() string`

GetFooter returns the Footer field if non-nil, zero value otherwise.

### GetFooterOk

`func (o *TemplateStyle) GetFooterOk() (*string, bool)`

GetFooterOk returns a tuple with the Footer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFooter

`func (o *TemplateStyle) SetFooter(v string)`

SetFooter sets Footer field to given value.

### HasFooter

`func (o *TemplateStyle) HasFooter() bool`

HasFooter returns a boolean if a field has been set.

### SetFooterNil

`func (o *TemplateStyle) SetFooterNil(b bool)`

 SetFooterNil sets the value for Footer to be an explicit nil

### UnsetFooter
`func (o *TemplateStyle) UnsetFooter()`

UnsetFooter ensures that no value is present for Footer, not even an explicit nil
### GetParties

`func (o *TemplateStyle) GetParties() string`

GetParties returns the Parties field if non-nil, zero value otherwise.

### GetPartiesOk

`func (o *TemplateStyle) GetPartiesOk() (*string, bool)`

GetPartiesOk returns a tuple with the Parties field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParties

`func (o *TemplateStyle) SetParties(v string)`

SetParties sets Parties field to given value.

### HasParties

`func (o *TemplateStyle) HasParties() bool`

HasParties returns a boolean if a field has been set.

### SetPartiesNil

`func (o *TemplateStyle) SetPartiesNil(b bool)`

 SetPartiesNil sets the value for Parties to be an explicit nil

### UnsetParties
`func (o *TemplateStyle) UnsetParties()`

UnsetParties ensures that no value is present for Parties, not even an explicit nil
### GetTitle

`func (o *TemplateStyle) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *TemplateStyle) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *TemplateStyle) SetTitle(v string)`

SetTitle sets Title field to given value.

### HasTitle

`func (o *TemplateStyle) HasTitle() bool`

HasTitle returns a boolean if a field has been set.

### SetTitleNil

`func (o *TemplateStyle) SetTitleNil(b bool)`

 SetTitleNil sets the value for Title to be an explicit nil

### UnsetTitle
`func (o *TemplateStyle) UnsetTitle()`

UnsetTitle ensures that no value is present for Title, not even an explicit nil
### GetTitleSide

`func (o *TemplateStyle) GetTitleSide() string`

GetTitleSide returns the TitleSide field if non-nil, zero value otherwise.

### GetTitleSideOk

`func (o *TemplateStyle) GetTitleSideOk() (*string, bool)`

GetTitleSideOk returns a tuple with the TitleSide field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitleSide

`func (o *TemplateStyle) SetTitleSide(v string)`

SetTitleSide sets TitleSide field to given value.

### HasTitleSide

`func (o *TemplateStyle) HasTitleSide() bool`

HasTitleSide returns a boolean if a field has been set.

### SetTitleSideNil

`func (o *TemplateStyle) SetTitleSideNil(b bool)`

 SetTitleSideNil sets the value for TitleSide to be an explicit nil

### UnsetTitleSide
`func (o *TemplateStyle) UnsetTitleSide()`

UnsetTitleSide ensures that no value is present for TitleSide, not even an explicit nil
### GetTable

`func (o *TemplateStyle) GetTable() string`

GetTable returns the Table field if non-nil, zero value otherwise.

### GetTableOk

`func (o *TemplateStyle) GetTableOk() (*string, bool)`

GetTableOk returns a tuple with the Table field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTable

`func (o *TemplateStyle) SetTable(v string)`

SetTable sets Table field to given value.

### HasTable

`func (o *TemplateStyle) HasTable() bool`

HasTable returns a boolean if a field has been set.

### SetTableNil

`func (o *TemplateStyle) SetTableNil(b bool)`

 SetTableNil sets the value for Table to be an explicit nil

### UnsetTable
`func (o *TemplateStyle) UnsetTable()`

UnsetTable ensures that no value is present for Table, not even an explicit nil
### GetTotal

`func (o *TemplateStyle) GetTotal() string`

GetTotal returns the Total field if non-nil, zero value otherwise.

### GetTotalOk

`func (o *TemplateStyle) GetTotalOk() (*string, bool)`

GetTotalOk returns a tuple with the Total field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotal

`func (o *TemplateStyle) SetTotal(v string)`

SetTotal sets Total field to given value.

### HasTotal

`func (o *TemplateStyle) HasTotal() bool`

HasTotal returns a boolean if a field has been set.

### SetTotalNil

`func (o *TemplateStyle) SetTotalNil(b bool)`

 SetTotalNil sets the value for Total to be an explicit nil

### UnsetTotal
`func (o *TemplateStyle) UnsetTotal()`

UnsetTotal ensures that no value is present for Total, not even an explicit nil
### GetCorners

`func (o *TemplateStyle) GetCorners() string`

GetCorners returns the Corners field if non-nil, zero value otherwise.

### GetCornersOk

`func (o *TemplateStyle) GetCornersOk() (*string, bool)`

GetCornersOk returns a tuple with the Corners field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCorners

`func (o *TemplateStyle) SetCorners(v string)`

SetCorners sets Corners field to given value.

### HasCorners

`func (o *TemplateStyle) HasCorners() bool`

HasCorners returns a boolean if a field has been set.

### SetCornersNil

`func (o *TemplateStyle) SetCornersNil(b bool)`

 SetCornersNil sets the value for Corners to be an explicit nil

### UnsetCorners
`func (o *TemplateStyle) UnsetCorners()`

UnsetCorners ensures that no value is present for Corners, not even an explicit nil
### GetDensity

`func (o *TemplateStyle) GetDensity() string`

GetDensity returns the Density field if non-nil, zero value otherwise.

### GetDensityOk

`func (o *TemplateStyle) GetDensityOk() (*string, bool)`

GetDensityOk returns a tuple with the Density field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDensity

`func (o *TemplateStyle) SetDensity(v string)`

SetDensity sets Density field to given value.

### HasDensity

`func (o *TemplateStyle) HasDensity() bool`

HasDensity returns a boolean if a field has been set.

### SetDensityNil

`func (o *TemplateStyle) SetDensityNil(b bool)`

 SetDensityNil sets the value for Density to be an explicit nil

### UnsetDensity
`func (o *TemplateStyle) UnsetDensity()`

UnsetDensity ensures that no value is present for Density, not even an explicit nil
### GetDateFormat

`func (o *TemplateStyle) GetDateFormat() string`

GetDateFormat returns the DateFormat field if non-nil, zero value otherwise.

### GetDateFormatOk

`func (o *TemplateStyle) GetDateFormatOk() (*string, bool)`

GetDateFormatOk returns a tuple with the DateFormat field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDateFormat

`func (o *TemplateStyle) SetDateFormat(v string)`

SetDateFormat sets DateFormat field to given value.

### HasDateFormat

`func (o *TemplateStyle) HasDateFormat() bool`

HasDateFormat returns a boolean if a field has been set.

### SetDateFormatNil

`func (o *TemplateStyle) SetDateFormatNil(b bool)`

 SetDateFormatNil sets the value for DateFormat to be an explicit nil

### UnsetDateFormat
`func (o *TemplateStyle) UnsetDateFormat()`

UnsetDateFormat ensures that no value is present for DateFormat, not even an explicit nil
### GetGroupThousands

`func (o *TemplateStyle) GetGroupThousands() bool`

GetGroupThousands returns the GroupThousands field if non-nil, zero value otherwise.

### GetGroupThousandsOk

`func (o *TemplateStyle) GetGroupThousandsOk() (*bool, bool)`

GetGroupThousandsOk returns a tuple with the GroupThousands field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGroupThousands

`func (o *TemplateStyle) SetGroupThousands(v bool)`

SetGroupThousands sets GroupThousands field to given value.

### HasGroupThousands

`func (o *TemplateStyle) HasGroupThousands() bool`

HasGroupThousands returns a boolean if a field has been set.

### SetGroupThousandsNil

`func (o *TemplateStyle) SetGroupThousandsNil(b bool)`

 SetGroupThousandsNil sets the value for GroupThousands to be an explicit nil

### UnsetGroupThousands
`func (o *TemplateStyle) UnsetGroupThousands()`

UnsetGroupThousands ensures that no value is present for GroupThousands, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


