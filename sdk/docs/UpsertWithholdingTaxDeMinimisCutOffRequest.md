# com.finbourne.lusid.model.UpsertWithholdingTaxDeMinimisCutOffRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fund** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**taxMarket** | **String** | The tax market the cut-off applies to: the country of the instrument that paid the income, not the tax country of the holder. It is compared exactly and case-sensitively, and it is not trimmed. Omitted for a cut-off that applies to every tax market. | [optional] [default to String]
**instrumentType** | **String** | The instrument type the cut-off applies to: the LUSID instrument type of the instrument that paid the income. It is compared exactly and case-sensitively. Omitted for a cut-off that applies to every instrument type. Available values: Bond, CashPerpetual, CapFloor, CashSettled, CreditDefaultSwap, ForwardRateAgreement, Future, FxForward, FxOption, Index, InterestRateSwap, QuotedSecurity, Repo, ExoticInstrument, Equity, InterestRateSwaption, EquityOption, FixedLeg, FloatingLeg, BespokeCashFlowsLeg, StructuredInstrument, TermDeposit, ContractForDifference, EquitySwap, CdsIndex, Basket, FundingLeg, FxSwap, SimpleInstrument, ExchangeTradedOption, ReferenceInstrument, ComplexBond, InflationLinkedBond, InflationSwap, SimpleCashFlowLoan, TotalReturnSwap, InflationLeg, FundShareClass, FlexibleLoan, Cash, UnsettledCash, MasteredInstrument, LoanFacility, FlexibleDeposit, FlexibleRepo, ToBeAnnounced, VolatilitySwap, ToBeAnnouncedOption, CommodityForward, BondOption, CdsOption, CommodityCalendarSwap, CapitalInterest, BondForward, PreferredShare, WholeLoanFacility, StripBond, Unknown. | [optional] [default to String]
**effectiveAt** | **String** | The effective datetime or cut label from which the cut-off applies. With the fund, the tax market and the instrument type it identifies the cut-off: a later effectiveAt for the same fund, tax market and instrument type supersedes it from then on. | [default to String]
**cutOffAmount** | **java.math.BigDecimal** | The cut-off amount, in the base currency of the claim&#39;s fund. A withholding tax reclaim claim is de minimis when its outstanding amount, in base currency at the trade-date rate, is at or below this amount. It must not be negative. At zero, no claim with an amount outstanding is de minimis. | [default to java.math.BigDecimal]

```java
import com.finbourne.lusid.model.UpsertWithholdingTaxDeMinimisCutOffRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId Fund = new ResourceId();
@jakarta.annotation.Nullable String TaxMarket = "example TaxMarket";
@jakarta.annotation.Nullable String InstrumentType = "example InstrumentType";
String EffectiveAt = "example EffectiveAt";
java.math.BigDecimal CutOffAmount = new java.math.BigDecimal("100.00");


UpsertWithholdingTaxDeMinimisCutOffRequest upsertWithholdingTaxDeMinimisCutOffRequestInstance = new UpsertWithholdingTaxDeMinimisCutOffRequest()
    .Fund(Fund)
    .TaxMarket(TaxMarket)
    .InstrumentType(InstrumentType)
    .EffectiveAt(EffectiveAt)
    .CutOffAmount(CutOffAmount);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
