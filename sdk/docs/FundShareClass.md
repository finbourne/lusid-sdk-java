# com.finbourne.lusid.model.FundShareClass
LUSID representation of a FundShareClass.  A ShareClass represents a pool of shares, held by investors, within a fund.   A ShareClass can represent a differing investment approach by either Fees,   Income, Currency Risk and Investor type.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**shortCode** | **String** | A short identifier, unique across a single fund, usually made up of the ShareClass components. Eg \&quot;A Accumulation Euro Hedged Class\&quot; could become \&quot;A Acc H EUR\&quot;. | [optional] [default to String]
**fundShareClassType** | **String** | Deprecated - use DistributionType instead. The type of distribution that the ShareClass will calculate. Can be either &#39;Income&#39; or &#39;Accumulation&#39; - Income classes will pay out and Accumulation classes will retain their ShareClass attributable income. Available values: Income, Accumulation. | [optional] [default to String]
**distributionPaymentType** | **String** | The tax treatment applied to any distributions calculated within the ShareClass. Can be either &#39;Net&#39; (Distribution Calculated net of tax) or &#39;Gross&#39; (Distribution calculated gross of tax). Available values: Invalid, Gross, Net. | [optional] [default to String]
**distributionType** | **String** | The type of distribution calculated for the ShareClass. Can be either &#39;Income&#39; or &#39;Accumulation&#39;. This is the field LUSID uses; it replaces the deprecated FundShareClassType. Available values: Income, Accumulation. | [optional] [default to String]
**hedging** | **String** | A flag to indicate the ShareClass is operating currency hedging as a means to limit currency risk as part of its investment strategy. Available values: Invalid, None, ApplyHedging. | [optional] [default to String]
**domCcy** | **String** | The domestic currency of the instrument. | [default to String]
**roundingConventions** | [**List&lt;SimpleRoundingConvention&gt;**](SimpleRoundingConvention.md) | Rounding Convention used for the FundShareClass quotes | [optional] [default to List<SimpleRoundingConvention>]
**roundingConventionUnits** | [**List&lt;SimpleRoundingConvention&gt;**](SimpleRoundingConvention.md) | Rounding Conventions used for the FundShareClass units | [optional] [default to List<SimpleRoundingConvention>]
**tradingConventions** | [**TradingConventions**](TradingConventions.md) |  | [optional] [default to TradingConventions]
**timeZoneConventions** | [**TimeZoneConventions**](TimeZoneConventions.md) |  | [optional] [default to TimeZoneConventions]

```java
import com.finbourne.lusid.model.FundShareClass;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String ShortCode = "example ShortCode";
@jakarta.annotation.Nullable String FundShareClassType = "example FundShareClassType";
@jakarta.annotation.Nullable String DistributionPaymentType = "example DistributionPaymentType";
@jakarta.annotation.Nullable String DistributionType = "example DistributionType";
@jakarta.annotation.Nullable String Hedging = "example Hedging";
String DomCcy = "example DomCcy";
@jakarta.annotation.Nullable List<SimpleRoundingConvention> RoundingConventions = new List<SimpleRoundingConvention>();
@jakarta.annotation.Nullable List<SimpleRoundingConvention> RoundingConventionUnits = new List<SimpleRoundingConvention>();
TradingConventions TradingConventions = new TradingConventions();
TimeZoneConventions TimeZoneConventions = new TimeZoneConventions();


FundShareClass fundShareClassInstance = new FundShareClass()
    .ShortCode(ShortCode)
    .FundShareClassType(FundShareClassType)
    .DistributionPaymentType(DistributionPaymentType)
    .DistributionType(DistributionType)
    .Hedging(Hedging)
    .DomCcy(DomCcy)
    .RoundingConventions(RoundingConventions)
    .RoundingConventionUnits(RoundingConventionUnits)
    .TradingConventions(TradingConventions)
    .TimeZoneConventions(TimeZoneConventions);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
