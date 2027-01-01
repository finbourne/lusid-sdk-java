# com.finbourne.lusid.model.NavType

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **String** | The Status of the Nav Type: Active, Inactive or InFlux. A follower added to a leader that already has finalised valuation points is InFlux until those points have been back-filled for it; it cannot be reported on while InFlux. Available values: Active, Inactive, InFlux. | [default to String]
**reportingFromValuationPointCode** | **String** | The code of the earliest of the leader&#39;s finalised valuation points a back-filled follower Nav Type can be reported from. That point carries the true-up of every earlier period the back-fill could not value and is reported with the status Initialising. Read-only; not set on a leader, on a follower that needed no back-fill, or while the follower is InFlux. | [optional] [default to String]
**taxLotSelectionCostBasisEffectiveFrom** | [**OffsetDateTime**](OffsetDateTime.md) | The effective date the Nav Type&#39;s tax lot selection cost basis is in force from. Absent when the current basis has been in force since the Nav Type was created. Read-only. | [optional] [default to OffsetDateTime]
**accountingMethodEffectiveFrom** | [**OffsetDateTime**](OffsetDateTime.md) | The effective date the Nav Type&#39;s accounting method is in force from. Absent when the current method has been in force since the Nav Type was created. Read-only. | [optional] [default to OffsetDateTime]
**amortisationMethodEffectiveFrom** | [**OffsetDateTime**](OffsetDateTime.md) | The effective date the Nav Type&#39;s amortisation method is in force from. Absent when the current method has been in force since the Nav Type was created. Read-only. | [optional] [default to OffsetDateTime]
**appliedAmortisationHorizon** | [**AmortisationHorizon**](AmortisationHorizon.md) |  | [optional] [default to AmortisationHorizon]
**code** | **String** | The Code for the Nav Type. Must be unique within the Fund. | [optional] [default to String]
**displayName** | **String** | The Display Name for the Nav Type. Must be unique within the Fund. | [optional] [default to String]
**description** | **String** | The Description for the Nav Type. | [optional] [default to String]
**chartOfAccountsId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**postingModuleCodes** | **List&lt;String&gt;** | The Posting Module Codes from which the rules to be applied are retrieved. | [optional] [default to List<String>]
**cleardownModuleCodes** | **List&lt;String&gt;** | The Cleardown Module Codes from which the rules to be applied are retrieved. | [optional] [default to List<String>]
**settlementConfiguration** | [**NavSettlementConfiguration**](NavSettlementConfiguration.md) |  | [default to NavSettlementConfiguration]
**valuationRecipeId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**holdingRecipeId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**accountingMethod** | **String** | Determines the accounting treatment given to the simple position portfolio&#39;s tax lots. A non-default value is required. Once the Nav Type has a finalised valuation point it is changed only from an effective date, by patching the Nav Type with an effectiveAt: disposals before that date keep the lots they relieved. A finalised valuation point on or after that date keeps its figures, and the difference is trued up in the next open valuation point. A change to or from AverageCost cannot be made from an effective date. Available values: AverageCost, FirstInFirstOut, LastInFirstOut, HighestCostFirst, LowestCostFirst, ProRateByUnits, ProRateByCost, ProRateByCostPortfolioCurrency, IntraDayThenFirstInFirstOut, LongTermHighestCostFirst, LongTermHighestCostFirstPortfolioCurrency, HighestCostFirstPortfolioCurrency, LowestCostFirstPortfolioCurrency, MaximumLossMinimumGain, MaximumLossMinimumGainPortfolioCurrency. | [default to String]
**subHoldingKeys** | **List&lt;String&gt;** | A set of unique transaction properties to group the derived transaction portfolio&#39;s holdings by, perhaps for strategy tagging. Each property must be from the &#39;Transaction&#39; domain and identified by a key in the format {domain}/{scope}/{code}, for example &#39;Transaction/strategies/quantsignal&#39;. See https://support.lusid.com/docs/how-do-i-register-sub-holding-keys-shks-with-a-portfolio for more information. | [optional] [default to List<String>]
**amortisationMethod** | **String** | The amortisation method used by the portfolio for the calculation. Once the Nav Type has a finalised valuation point it is changed only from an effective date, by patching the Nav Type with an effectiveAt: amortisation booked to that date is kept and the new method applies from it. A finalised valuation point on or after that date keeps its figures, and the difference is trued up in the next open valuation point. Available values: NoAmortisation, StraightLine, EffectiveYield, StraightLineSettlementDate, EffectiveYieldSettlementDate. | [default to String]
**amortisationHorizon** | [**AmortisationHorizon**](AmortisationHorizon.md) |  | [optional] [default to AmortisationHorizon]
**transactionTypeScope** | **String** | The scope of the transaction types. | [default to String]
**cashGainLossCalculationDate** | **String** | The option when the Cash Gain Loss to be calulated, TransactionDate/SettlementDate. A non-default value is required. Available values: SettlementDate, TransactionDate. | [default to String]
**amortisationRuleSetId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**leaderNavTypeCode** | **String** | The code of the Nav Type that this Nav Type will follow when set. | [optional] [default to String]
**transactionTemplateScope** | **String** | The Transaction Template Scope used by the NavType. | [default to String]
**transactionExclusionFilter** | **String** | Optional filter expression to exclude specific transactions from this NavType&#39;s derived portfolios. The filter can reference Transaction, Portfolio, or Instrument fields and properties. The filter can be changed by patching the NavType, which propagates it to the NavType&#39;s derived portfolios. A NavType never inherits the filter of the Fund&#39;s portfolios: omitting the filter, or setting it to an empty string, means no filter. A transaction amended across a Final valuation point so that it newly matches the filter is reversed in the next valuation point, and one amended so that it stops matching is posted in the next valuation point as a true-up. | [optional] [default to String]
**pricingBasis** | **String** | The side of the quote this Nav Type values the fund on: Mid, Bid or Ask. Overrides the pricing basis of the valuation recipe&#39;s market options for this Nav Type only, so a bid NAV and an ask NAV can share one recipe. Omit it to value on the recipe&#39;s own pricing basis. Available values: Mid, Bid, Ask. | [optional] [default to String]
**swingPricing** | [**SwingPricingRule**](SwingPricingRule.md) |  | [optional] [default to SwingPricingRule]
**notionalDealingCostTableId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**valuationTemplateId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**chargeableGainsRegime** | **String** | The chargeable gains regime the Nav Type&#39;s derived portfolio is elected into. This can be: Default or UkChargeableGains. Omit it, or supply Default, to leave the derived portfolio inheriting its parent portfolio&#39;s regime. Under UkChargeableGains, in-scope holdings in the derived portfolio are depleted under the UK chargeable gains rules regardless of the Nav Type&#39;s accounting method; it requires the Fund&#39;s base currency to be GBP. Available values: Default, UkChargeableGains. | [optional] [default to String]
**lossDeferralRegime** | **String** | The loss deferral regime the Nav Type&#39;s derived portfolio is elected into. This can be: Default or UsWashSales. Omit it, or supply Default, to leave the derived portfolio inheriting its parent portfolio&#39;s regime. UsWashSales elects the derived portfolio into the US wash sale rule, on top of the Nav Type&#39;s accounting method; it requires the Fund&#39;s base currency to be USD and an accounting method other than AverageCost, cannot be combined with the UkChargeableGains chargeable gains regime on the same Nav Type, and is only available to domains that have been enabled for it. Available values: Default, UsWashSales. | [optional] [default to String]
**cashCostReliefMethod** | **String** | How this Nav Type relieves base cost when a cash position&#39;s local balance reduces towards zero. This can be: AverageCost or SettlementAmount. Omit it, or supply AverageCost, and a cash disposal releases the position&#39;s average base cost and posts the difference to the contra leg as realised FX on the settlement date. Under SettlementAmount, a cash disposal releases the base amount at which the contra leg of the same transaction is posted, so the settlement nets to nil in base currency and no realised FX is posted on the cash leg; the cash position then carries the unrecognised FX in its base cost until the deemed exposure event recognises it. It cannot be combined with calculateTradeDateToSettlementFxPnL, whether set on the Nav Type&#39;s settlement configuration or inherited from a portfolio&#39;s; a valuation point on the Nav Type fails while a transaction type in its scope turns calculateTradeDateToSettlementFxPnL on for a movement; and it can be changed on an existing Nav Type only while the Nav Type has no positions. Available values: AverageCost, SettlementAmount. | [optional] [default to String]
**shareClassClosureResidualAccount** | **String** | The code of the account in this Nav Type&#39;s chart of accounts that a share class&#39;s residual NAV is written off into when the class is redeemed to zero units in issue with a residual within the Fund&#39;s share class closure tolerance: a fund-level P&amp;L account, so the residual is apportioned to the remaining classes like any other fund P&amp;L. System journal entry lines book the residual on it twice, under the class&#39;s key and at fund level, so the class gives it up and the fund takes it with dealing untouched; they appear in the journal entry lines and trial balance from the valuation point that wrote it off onwards. Omit it to leave such a class keeping its residual, which the valuation point reports. | [optional] [default to String]
**taxLotSelectionCostBasis** | **String** | The cost a cost-ranking accounting method (such as HighestCostFirst) ranks tax lots on in the Nav Type&#39;s derived portfolios. This can be: Cost or AmortisedCost. Omit it, or supply Default, and the Nav Type follows the tax lot selection cost basis of its portfolio. Until the Nav Type has a finalised valuation point a change applies to its whole history. After that it is changed only from an effective date, by patching the Nav Type with an effectiveAt: disposals before that date keep the lots they relieved, and only disposals on or after it use the new basis. A finalised valuation point on or after the effective date keeps its figures, and the difference is trued up in the next open valuation point. Replacing a whole Nav Type in a Fund patch without this field, or with Default, leaves its basis as it is: to have the Nav Type follow its portfolio again, patch this field of the Nav Type. A Nav Type created before this field existed shows the basis its portfolio had when the Nav Type was created. Available values: Default, Cost, AmortisedCost. | [optional] [default to String]

```java
import com.finbourne.lusid.model.NavType;
import java.util.*;
import java.lang.System;
import java.net.URI;

String Status = "example Status";
@jakarta.annotation.Nullable String ReportingFromValuationPointCode = "example ReportingFromValuationPointCode";
@jakarta.annotation.Nullable OffsetDateTime TaxLotSelectionCostBasisEffectiveFrom = OffsetDateTime.now();
@jakarta.annotation.Nullable OffsetDateTime AccountingMethodEffectiveFrom = OffsetDateTime.now();
@jakarta.annotation.Nullable OffsetDateTime AmortisationMethodEffectiveFrom = OffsetDateTime.now();
AmortisationHorizon AppliedAmortisationHorizon = new AmortisationHorizon();
@jakarta.annotation.Nullable String Code = "example Code";
@jakarta.annotation.Nullable String DisplayName = "example DisplayName";
@jakarta.annotation.Nullable String Description = "example Description";
ResourceId ChartOfAccountsId = new ResourceId();
@jakarta.annotation.Nullable List<String> PostingModuleCodes = new List<String>();
@jakarta.annotation.Nullable List<String> CleardownModuleCodes = new List<String>();
NavSettlementConfiguration SettlementConfiguration = new NavSettlementConfiguration();
ResourceId ValuationRecipeId = new ResourceId();
ResourceId HoldingRecipeId = new ResourceId();
String AccountingMethod = "example AccountingMethod";
@jakarta.annotation.Nullable List<String> SubHoldingKeys = new List<String>();
String AmortisationMethod = "example AmortisationMethod";
AmortisationHorizon AmortisationHorizon = new AmortisationHorizon();
String TransactionTypeScope = "example TransactionTypeScope";
String CashGainLossCalculationDate = "example CashGainLossCalculationDate";
ResourceId AmortisationRuleSetId = new ResourceId();
@jakarta.annotation.Nullable String LeaderNavTypeCode = "example LeaderNavTypeCode";
String TransactionTemplateScope = "example TransactionTemplateScope";
@jakarta.annotation.Nullable String TransactionExclusionFilter = "example TransactionExclusionFilter";
@jakarta.annotation.Nullable String PricingBasis = "example PricingBasis";
SwingPricingRule SwingPricing = new SwingPricingRule();
ResourceId NotionalDealingCostTableId = new ResourceId();
ResourceId ValuationTemplateId = new ResourceId();
@jakarta.annotation.Nullable String ChargeableGainsRegime = "example ChargeableGainsRegime";
@jakarta.annotation.Nullable String LossDeferralRegime = "example LossDeferralRegime";
@jakarta.annotation.Nullable String CashCostReliefMethod = "example CashCostReliefMethod";
@jakarta.annotation.Nullable String ShareClassClosureResidualAccount = "example ShareClassClosureResidualAccount";
@jakarta.annotation.Nullable String TaxLotSelectionCostBasis = "example TaxLotSelectionCostBasis";


NavType navTypeInstance = new NavType()
    .Status(Status)
    .ReportingFromValuationPointCode(ReportingFromValuationPointCode)
    .TaxLotSelectionCostBasisEffectiveFrom(TaxLotSelectionCostBasisEffectiveFrom)
    .AccountingMethodEffectiveFrom(AccountingMethodEffectiveFrom)
    .AmortisationMethodEffectiveFrom(AmortisationMethodEffectiveFrom)
    .AppliedAmortisationHorizon(AppliedAmortisationHorizon)
    .Code(Code)
    .DisplayName(DisplayName)
    .Description(Description)
    .ChartOfAccountsId(ChartOfAccountsId)
    .PostingModuleCodes(PostingModuleCodes)
    .CleardownModuleCodes(CleardownModuleCodes)
    .SettlementConfiguration(SettlementConfiguration)
    .ValuationRecipeId(ValuationRecipeId)
    .HoldingRecipeId(HoldingRecipeId)
    .AccountingMethod(AccountingMethod)
    .SubHoldingKeys(SubHoldingKeys)
    .AmortisationMethod(AmortisationMethod)
    .AmortisationHorizon(AmortisationHorizon)
    .TransactionTypeScope(TransactionTypeScope)
    .CashGainLossCalculationDate(CashGainLossCalculationDate)
    .AmortisationRuleSetId(AmortisationRuleSetId)
    .LeaderNavTypeCode(LeaderNavTypeCode)
    .TransactionTemplateScope(TransactionTemplateScope)
    .TransactionExclusionFilter(TransactionExclusionFilter)
    .PricingBasis(PricingBasis)
    .SwingPricing(SwingPricing)
    .NotionalDealingCostTableId(NotionalDealingCostTableId)
    .ValuationTemplateId(ValuationTemplateId)
    .ChargeableGainsRegime(ChargeableGainsRegime)
    .LossDeferralRegime(LossDeferralRegime)
    .CashCostReliefMethod(CashCostReliefMethod)
    .ShareClassClosureResidualAccount(ShareClassClosureResidualAccount)
    .TaxLotSelectionCostBasis(TaxLotSelectionCostBasis);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
