# com.finbourne.lusid.model.Portfolio
A portfolio of a particular type.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | [**URI**](URI.md) | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. | [optional] [default to URI]
**id** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**type** | **String** | The type of the portfolio. Available values: Transaction, Reference, DerivedTransaction, SimplePosition, Composite. | [default to String]
**displayName** | **String** | The name of the portfolio. | [default to String]
**description** | **String** | The long form description of the portfolio. | [optional] [default to String]
**created** | [**OffsetDateTime**](OffsetDateTime.md) | The effective datetime at which the portfolio was created. No transactions or constituents can be added to the portfolio before this date. | [default to OffsetDateTime]
**enablementDate** | [**OffsetDateTime**](OffsetDateTime.md) | The effective datetime from which instrument events and corporate actions are generated and applied to the portfolio. Transactions and holdings booked to the portfolio contribute to holdings, valuations and other computed results from its creation date whatever the enablement date. Defaults to the portfolio&#39;s creation date when not explicitly set. | [optional] [default to OffsetDateTime]
**parentPortfolioId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**parentPortfolioIds** | [**List&lt;ResourceId&gt;**](ResourceId.md) | The scope and code of each portfolio this portfolio takes its contents from: the parent of a derived transaction portfolio, or the constituents of a composite portfolio at the effective date. Empty for a portfolio with no parent. | [optional] [default to List<ResourceId>]
**version** | [**Version**](Version.md) |  | [optional] [default to Version]
**stagedModifications** | [**StagedModificationsInfo**](StagedModificationsInfo.md) |  | [optional] [default to StagedModificationsInfo]
**isDerived** | **Boolean** | Whether or not this is a derived portfolio. | [optional] [default to Boolean]
**baseCurrency** | **String** | The base currency of the portfolio. | [optional] [default to String]
**properties** | [**Map&lt;String, Property&gt;**](Property.md) | The requested portfolio properties. These will be from the &#39;Portfolio&#39; domain. | [optional] [default to Map<String, Property>]
**relationships** | [**List&lt;Relationship&gt;**](Relationship.md) | A set of relationships associated to the portfolio. | [optional] [default to List<Relationship>]
**instrumentScopes** | **List&lt;String&gt;** | The instrument scope resolution strategy of this portfolio. | [optional] [default to List<String>]
**accountingMethod** | **String** | The AccountingMethod used for the portfolio. Available values: Default, AverageCost, FirstInFirstOut, LastInFirstOut, HighestCostFirst, LowestCostFirst, ProRateByUnits, ProRateByCost, ProRateByCostPortfolioCurrency, IntraDayThenFirstInFirstOut, LongTermHighestCostFirst, LongTermHighestCostFirstPortfolioCurrency, HighestCostFirstPortfolioCurrency, LowestCostFirstPortfolioCurrency, MaximumLossMinimumGain, MaximumLossMinimumGainPortfolioCurrency. | [optional] [default to String]
**amortisationMethod** | **String** | The amortisation method used by the portfolio for the calculation. Available values: NoAmortisation, StraightLine, EffectiveYield, StraightLineSettlementDate, EffectiveYieldSettlementDate. | [optional] [default to String]
**transactionTypeScope** | **String** | The scope of the transaction types. | [optional] [default to String]
**cashGainLossCalculationDate** | **String** | The scope of the transaction types. | [optional] [default to String]
**instrumentEventConfiguration** | [**InstrumentEventConfiguration**](InstrumentEventConfiguration.md) |  | [optional] [default to InstrumentEventConfiguration]
**amortisationRuleSetId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**taxRuleSetScope** | **String** | The scope of the tax rule sets for this portfolio. | [optional] [default to String]
**settlementConfiguration** | [**PortfolioSettlementConfiguration**](PortfolioSettlementConfiguration.md) |  | [optional] [default to PortfolioSettlementConfiguration]
**transactionExclusionFilter** | **String** | A filter expression that identifies transactions to exclude when building the transaction portfolio&#39;s transactions and holdings. Transactions matching this filter are flagged as excluded. | [optional] [default to String]
**taxLotSelectionCostBasis** | **String** | The cost figure that cost-referencing accounting methods evaluate when selecting tax lots for a disposal. This can be: Cost or AmortisedCost. Defaults to Cost if not specified. Supply Default to explicitly reset it; a reset or never-configured basis reads back as absent. Available values: Default, Cost, AmortisedCost. | [optional] [default to String]
**fractionalUnitsTrueUpConfiguration** | [**FractionalUnitsTrueUpConfiguration**](FractionalUnitsTrueUpConfiguration.md) |  | [optional] [default to FractionalUnitsTrueUpConfiguration]
**holdingsFungibility** | **String** | Whether the portfolio&#39;s holdings are fungible across the currencies of a currency group. This can be: Default or Enabled. Defaults to Default if not specified, which currently means holdings fungibility is not applied. Supply Default to explicitly reset it; a reset or never-configured flag reads back as absent. Available values: Default, Enabled. | [optional] [default to String]
**chargeableGainsRegime** | **String** | The chargeable gains regime the portfolio is elected into. This can be: Default or UkChargeableGains. Defaults to Default if not specified, which means no chargeable gains pooling is applied. Under UkChargeableGains, in-scope holdings (equities, preferred shares, fund share classes and simple instruments) are depleted under the UK chargeable gains rules regardless of the accounting method on the portfolio, transaction or custodian account; other holdings use the portfolio&#39;s accounting method. Supply Default to explicitly reset it; a reset or never-configured regime reads back as absent. Available values: Default, UkChargeableGains. | [optional] [default to String]
**lossDeferralRegime** | **String** | The loss deferral regime the portfolio is elected into. This can be: Default or UsWashSales. Defaults to Default if not specified, which means no loss deferral rule is applied. UsWashSales elects the portfolio into the US wash sale rule, which applies on top of the portfolio&#39;s accounting method. It requires a USD base currency and an accounting method other than AverageCost, cannot be combined with the UkChargeableGains chargeable gains regime, and is only available to domains that have been enabled for it. Supply Default to explicitly reset it; a reset or never-configured regime reads back as absent. Available values: Default, UsWashSales. | [optional] [default to String]
**amortisationHorizon** | [**AmortisationHorizon**](AmortisationHorizon.md) |  | [optional] [default to AmortisationHorizon]
**amortisationRecognitionSchedule** | [**AmortisationRecognitionSchedule**](AmortisationRecognitionSchedule.md) |  | [optional] [default to AmortisationRecognitionSchedule]
**whtParameters** | [**WhtParameters**](WhtParameters.md) |  | [optional] [default to WhtParameters]
**timeZoneConventions** | [**PortfolioTimeZoneConventions**](PortfolioTimeZoneConventions.md) |  | [optional] [default to PortfolioTimeZoneConventions]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]

```java
import com.finbourne.lusid.model.Portfolio;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable URI Href = URI.create("http://example.com/Href");
ResourceId Id = new ResourceId();
String Type = "example Type";
String DisplayName = "example DisplayName";
@jakarta.annotation.Nullable String Description = "example Description";
OffsetDateTime Created = OffsetDateTime.now();
@jakarta.annotation.Nullable OffsetDateTime EnablementDate = OffsetDateTime.now();
ResourceId ParentPortfolioId = new ResourceId();
@jakarta.annotation.Nullable List<ResourceId> ParentPortfolioIds = new List<ResourceId>();
Version Version = new Version();
StagedModificationsInfo StagedModifications = new StagedModificationsInfo();
Boolean IsDerived = true;
@jakarta.annotation.Nullable String BaseCurrency = "example BaseCurrency";
@jakarta.annotation.Nullable Map<String, Property> Properties = new Map<String, Property>();
@jakarta.annotation.Nullable List<Relationship> Relationships = new List<Relationship>();
@jakarta.annotation.Nullable List<String> InstrumentScopes = new List<String>();
String AccountingMethod = "example AccountingMethod";
@jakarta.annotation.Nullable String AmortisationMethod = "example AmortisationMethod";
@jakarta.annotation.Nullable String TransactionTypeScope = "example TransactionTypeScope";
@jakarta.annotation.Nullable String CashGainLossCalculationDate = "example CashGainLossCalculationDate";
InstrumentEventConfiguration InstrumentEventConfiguration = new InstrumentEventConfiguration();
ResourceId AmortisationRuleSetId = new ResourceId();
@jakarta.annotation.Nullable String TaxRuleSetScope = "example TaxRuleSetScope";
PortfolioSettlementConfiguration SettlementConfiguration = new PortfolioSettlementConfiguration();
@jakarta.annotation.Nullable String TransactionExclusionFilter = "example TransactionExclusionFilter";
@jakarta.annotation.Nullable String TaxLotSelectionCostBasis = "example TaxLotSelectionCostBasis";
FractionalUnitsTrueUpConfiguration FractionalUnitsTrueUpConfiguration = new FractionalUnitsTrueUpConfiguration();
@jakarta.annotation.Nullable String HoldingsFungibility = "example HoldingsFungibility";
@jakarta.annotation.Nullable String ChargeableGainsRegime = "example ChargeableGainsRegime";
@jakarta.annotation.Nullable String LossDeferralRegime = "example LossDeferralRegime";
AmortisationHorizon AmortisationHorizon = new AmortisationHorizon();
AmortisationRecognitionSchedule AmortisationRecognitionSchedule = new AmortisationRecognitionSchedule();
WhtParameters WhtParameters = new WhtParameters();
PortfolioTimeZoneConventions TimeZoneConventions = new PortfolioTimeZoneConventions();
@jakarta.annotation.Nullable List<Link> Links = new List<Link>();


Portfolio portfolioInstance = new Portfolio()
    .Href(Href)
    .Id(Id)
    .Type(Type)
    .DisplayName(DisplayName)
    .Description(Description)
    .Created(Created)
    .EnablementDate(EnablementDate)
    .ParentPortfolioId(ParentPortfolioId)
    .ParentPortfolioIds(ParentPortfolioIds)
    .Version(Version)
    .StagedModifications(StagedModifications)
    .IsDerived(IsDerived)
    .BaseCurrency(BaseCurrency)
    .Properties(Properties)
    .Relationships(Relationships)
    .InstrumentScopes(InstrumentScopes)
    .AccountingMethod(AccountingMethod)
    .AmortisationMethod(AmortisationMethod)
    .TransactionTypeScope(TransactionTypeScope)
    .CashGainLossCalculationDate(CashGainLossCalculationDate)
    .InstrumentEventConfiguration(InstrumentEventConfiguration)
    .AmortisationRuleSetId(AmortisationRuleSetId)
    .TaxRuleSetScope(TaxRuleSetScope)
    .SettlementConfiguration(SettlementConfiguration)
    .TransactionExclusionFilter(TransactionExclusionFilter)
    .TaxLotSelectionCostBasis(TaxLotSelectionCostBasis)
    .FractionalUnitsTrueUpConfiguration(FractionalUnitsTrueUpConfiguration)
    .HoldingsFungibility(HoldingsFungibility)
    .ChargeableGainsRegime(ChargeableGainsRegime)
    .LossDeferralRegime(LossDeferralRegime)
    .AmortisationHorizon(AmortisationHorizon)
    .AmortisationRecognitionSchedule(AmortisationRecognitionSchedule)
    .WhtParameters(WhtParameters)
    .TimeZoneConventions(TimeZoneConventions)
    .Links(Links);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
