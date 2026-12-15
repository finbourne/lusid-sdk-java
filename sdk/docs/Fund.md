# com.finbourne.lusid.model.Fund
A Fund entity.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | [**URI**](URI.md) | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. | [optional] [default to URI]
**id** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**displayName** | **String** | The name of the Fund. | [optional] [default to String]
**description** | **String** | A description for the Fund. | [optional] [default to String]
**baseCurrency** | **String** | The base currency of the Fund in ISO 4217 currency code format. All portfolios must be of a matching base currency. | [optional] [default to String]
**investorStructure** | **String** | The Investor structure to be used by the Fund. Available values: NonUnitised, Classes. | [default to String]
**portfolioIds** | [**List&lt;PortfolioEntityIdWithDetails&gt;**](PortfolioEntityIdWithDetails.md) | A list of the portfolios on the fund, which are part of the Fund. Note: These must all have the same base currency, which must also match the Fund Base Currency. | [optional] [default to List<PortfolioEntityIdWithDetails>]
**fundConfigurationId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**shortCode** | **String** | A short code for the Fund. A fund structure tags journal entry lines with the short code of the member they originated from, so it should be unique across the funds of one structure. Optional. | [optional] [default to String]
**aborId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**shareClassInstruments** | [**List&lt;InstrumentResolutionDetail&gt;**](InstrumentResolutionDetail.md) | Details the user-provided instrument identifiers and the instrument resolved from them. These would be decommissioned in favour of the new AllocationGroups and ShareClasses structures. | [optional] [default to List<InstrumentResolutionDetail>]
**type** | **String** | The kind of vehicle the fund is, one of the values of the system/fundVehicleType data type. Master and Feeder are deprecated: the structural role of a fund now lives on its fund structure node, and a fund with either type cannot be a member of a fund structure. Available values: Standalone, Master, Feeder, SPV, AIV, TaxBlocker, CarryVehicle, SponsorCommitmentVehicle, CoInvestVehicle, GPInterestHolder, SMA, CTA. | [optional] [default to String]
**taxTransparency** | **String** | Whether the Fund is looked through for tax: Transparent passes its income and gains to its holders as their own, Opaque is taxed in its own right. Optional; if not set, a TaxBlocker is Opaque and a CarryVehicle or GPInterestHolder is Transparent. A fund structure requires it on every SPV and AIV member. Available values: Transparent, Opaque. | [optional] [default to String]
**inceptionDate** | [**OffsetDateTime**](OffsetDateTime.md) | Inception date of the Fund | [default to OffsetDateTime]
**decimalPlaces** | **Integer** | Number of decimal places for reporting | [optional] [default to Integer]
**shareClassClosureTolerance** | **java.math.BigDecimal** | The largest residual NAV, as an absolute amount in the Fund&#39;s base currency, that a share class redeemed to zero units in issue has written off to the Fund automatically at the valuation point where it reaches zero units. The residual is compared after rounding to the base currency&#39;s minor unit, half away from zero, so a tolerance of zero still writes off a residual that rounds to nothing in that currency and keeps one of half a minor unit or more. A residual above the tolerance stays on the class and the valuation point carries a diagnostic. Cannot be negative. Optional; defaults to 10. | [optional] [default to java.math.BigDecimal]
**yearEndDate** | [**DayMonth**](DayMonth.md) |  | [optional] [default to DayMonth]
**primaryNavType** | [**NavType**](NavType.md) |  | [optional] [default to NavType]
**additionalNavTypes** | [**List&lt;NavType&gt;**](NavType.md) | The definitions for any additional NAVs on the Fund. | [optional] [default to List<NavType>]
**properties** | [**Map&lt;String, Property&gt;**](Property.md) | A set of properties for the Fund. | [optional] [default to Map<String, Property>]
**createInstrument** | **Boolean** | Whether to master an instrument upon fund creation. For unitised funds (Classes, Series, or Partners), an instrument is mastered per share class. A share class that supplies no ClientInternal identifier gets one of {FundScope}:{Code}:{ShareClassShortCode}. For non-unitised funds, a single instrument is mastered for the fund itself, with a ClientInternal identifier of {FundScope}:{Code}. Defaults to false. | [optional] [default to Boolean]
**instrumentScope** | **String** | The scope in which instruments are mastered when CreateInstrument is true. For non-unitised funds the fund scope also forms part of the fund instrument&#39;s ClientInternal identifier: {FundScope}:{Code}. Defaults to the default instrument scope. Legacy share class instruments are resolved via ShareClassInstrumentScopes instead. | [optional] [default to String]
**allocationGroups** | [**List&lt;AllocationGroup&gt;**](AllocationGroup.md) | An optional list of Allocation Group definitions for the Fund. | [optional] [default to List<AllocationGroup>]
**shareClasses** | [**List&lt;ShareClass&gt;**](ShareClass.md) | An optional list of Share Class definitions for the Fund. | [optional] [default to List<ShareClass>]
**fundInstrument** | [**FundInstrument**](FundInstrument.md) |  | [optional] [default to FundInstrument]
**pricingMethodology** | [**PricingMethodology**](PricingMethodology.md) |  | [optional] [default to PricingMethodology]
**reportingPrices** | [**List&lt;ReportingPrice&gt;**](ReportingPrice.md) | Share class prices the Fund publishes at each valuation point under labels of its own, alongside the dealing price, for example a mid price for performance reporting. Optional. Each source other than Mid must be published by the valuation recipe of every active NAV type. Labels must be unique and cannot be dealingPrice, dealingBid or dealingOffer. Patch the list whole at /reportingPrices. | [optional] [default to List<ReportingPrice>]
**dealingEstimates** | [**DealingEstimates**](DealingEstimates.md) |  | [optional] [default to DealingEstimates]
**version** | [**Version**](Version.md) |  | [optional] [default to Version]
**whtParameters** | [**WhtParameters**](WhtParameters.md) |  | [optional] [default to WhtParameters]
**valuationTemplateId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**partnershipAccountingPortfolioId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**timeZoneConventions** | [**TimeZoneConventions**](TimeZoneConventions.md) |  | [optional] [default to TimeZoneConventions]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]

```java
import com.finbourne.lusid.model.Fund;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable URI Href = URI.create("http://example.com/Href");
ResourceId Id = new ResourceId();
@jakarta.annotation.Nullable String DisplayName = "example DisplayName";
@jakarta.annotation.Nullable String Description = "example Description";
@jakarta.annotation.Nullable String BaseCurrency = "example BaseCurrency";
String InvestorStructure = "example InvestorStructure";
@jakarta.annotation.Nullable List<PortfolioEntityIdWithDetails> PortfolioIds = new List<PortfolioEntityIdWithDetails>();
ResourceId FundConfigurationId = new ResourceId();
@jakarta.annotation.Nullable String ShortCode = "example ShortCode";
ResourceId AborId = new ResourceId();
@jakarta.annotation.Nullable List<InstrumentResolutionDetail> ShareClassInstruments = new List<InstrumentResolutionDetail>();
@jakarta.annotation.Nullable String Type = "example Type";
@jakarta.annotation.Nullable String TaxTransparency = "example TaxTransparency";
OffsetDateTime InceptionDate = OffsetDateTime.now();
@jakarta.annotation.Nullable Integer DecimalPlaces = new Integer("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal ShareClassClosureTolerance = new java.math.BigDecimal("100.00");
DayMonth YearEndDate = new DayMonth();
NavType PrimaryNavType = new NavType();
@jakarta.annotation.Nullable List<NavType> AdditionalNavTypes = new List<NavType>();
@jakarta.annotation.Nullable Map<String, Property> Properties = new Map<String, Property>();
Boolean CreateInstrument = true;
@jakarta.annotation.Nullable String InstrumentScope = "example InstrumentScope";
@jakarta.annotation.Nullable List<AllocationGroup> AllocationGroups = new List<AllocationGroup>();
@jakarta.annotation.Nullable List<ShareClass> ShareClasses = new List<ShareClass>();
FundInstrument FundInstrument = new FundInstrument();
PricingMethodology PricingMethodology = new PricingMethodology();
@jakarta.annotation.Nullable List<ReportingPrice> ReportingPrices = new List<ReportingPrice>();
DealingEstimates DealingEstimates = new DealingEstimates();
Version Version = new Version();
WhtParameters WhtParameters = new WhtParameters();
ResourceId ValuationTemplateId = new ResourceId();
ResourceId PartnershipAccountingPortfolioId = new ResourceId();
TimeZoneConventions TimeZoneConventions = new TimeZoneConventions();
@jakarta.annotation.Nullable List<Link> Links = new List<Link>();


Fund fundInstance = new Fund()
    .Href(Href)
    .Id(Id)
    .DisplayName(DisplayName)
    .Description(Description)
    .BaseCurrency(BaseCurrency)
    .InvestorStructure(InvestorStructure)
    .PortfolioIds(PortfolioIds)
    .FundConfigurationId(FundConfigurationId)
    .ShortCode(ShortCode)
    .AborId(AborId)
    .ShareClassInstruments(ShareClassInstruments)
    .Type(Type)
    .TaxTransparency(TaxTransparency)
    .InceptionDate(InceptionDate)
    .DecimalPlaces(DecimalPlaces)
    .ShareClassClosureTolerance(ShareClassClosureTolerance)
    .YearEndDate(YearEndDate)
    .PrimaryNavType(PrimaryNavType)
    .AdditionalNavTypes(AdditionalNavTypes)
    .Properties(Properties)
    .CreateInstrument(CreateInstrument)
    .InstrumentScope(InstrumentScope)
    .AllocationGroups(AllocationGroups)
    .ShareClasses(ShareClasses)
    .FundInstrument(FundInstrument)
    .PricingMethodology(PricingMethodology)
    .ReportingPrices(ReportingPrices)
    .DealingEstimates(DealingEstimates)
    .Version(Version)
    .WhtParameters(WhtParameters)
    .ValuationTemplateId(ValuationTemplateId)
    .PartnershipAccountingPortfolioId(PartnershipAccountingPortfolioId)
    .TimeZoneConventions(TimeZoneConventions)
    .Links(Links);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
