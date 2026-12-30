# com.finbourne.lusid.model.ComplexBond
LUSID representation of a Complex Bond.  Including Floating, Fixed-to-float, Sinkable, Callable, Puttable, and Mortgage Backed Securities.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**identifiers** | **Map&lt;String, String&gt;** | External market codes and identifiers for the bond, e.g. ISIN. | [optional] [default to Map<String, String>]
**calculationType** | **String** | The calculation type applied to the bond coupon amount. This is required for bonds that have a particular type of computing the period coupon, such as simple compounding,  irregular coupons etc.  The default CalculationType is &#x60;Standard&#x60;, which returns a coupon amount equal to Principal docker-compose.yml Dockerfile Dockerfile.cicd docs generate justfile LICENSE.md publish README.md resources test_sdk Coupon Rate / Coupon Frequency. Coupon Frequency is 12M / Payment Frequency.  Payment Frequency can be 1M, 3M, 6M, 12M etc. So Coupon Frequency can be 12, 4, 2, 1 respectively.  A &#x60;Standard&#x60; coupon stays Principal docker-compose.yml Dockerfile Dockerfile.cicd docs generate justfile LICENSE.md publish README.md resources test_sdk Coupon Rate / Coupon Frequency on every regular (non-stub) period whatever the day count convention, while the accrued interest follows the day count.  So on an Act360 or Act365 bond the accrued interest on the day before a payment can be more or less than the coupon.  Use &#x60;DayCountCoupon&#x60; when each coupon is Principal docker-compose.yml Dockerfile Dockerfile.cicd docs generate justfile LICENSE.md publish README.md resources test_sdk Coupon Rate docker-compose.yml Dockerfile Dockerfile.cicd docs generate justfile LICENSE.md publish README.md resources test_sdk YearFraction(accrual start date, accrual end date), so that it equals the interest accrued over the period.  On an asset-backed bond &#x60;Standard&#x60; pays Principal docker-compose.yml Dockerfile Dockerfile.cicd docs generate justfile LICENSE.md publish README.md resources test_sdk Coupon Rate docker-compose.yml Dockerfile Dockerfile.cicd docs generate justfile LICENSE.md publish README.md resources test_sdk YearFraction(accrual start date, accrual end date) on the outstanding face. Use &#x60;StandardRateOverFrequency&#x60; for an asset-backed bond that pays Principal docker-compose.yml Dockerfile Dockerfile.cicd docs generate justfile LICENSE.md publish README.md resources test_sdk Coupon Rate / Coupon Frequency on the outstanding face on every regular period; its accrued interest builds evenly to the coupon over the days of each regular period, so it equals the coupon at the period end, and its stubs are as under &#x60;Standard&#x60;. A bond that is not asset-backed pays and accrues exactly as under &#x60;Standard&#x60;.    Supported string (enumeration) values are: [Standard, DayCountCoupon, NoCalculationFloater, BrazilFixedCoupon, StandardWithCappedAccruedInterest, StandardRateOverFrequency]. | [optional] [default to String]
**schedules** | [**List&lt;Schedule&gt;**](Schedule.md) | schedules. | [optional] [default to List<Schedule>]
**originalIssuePrice** | **java.math.BigDecimal** | The price the complex bond was issued at. This is to be entered as a percentage of par, for example a value of 98.5 would represent 98.5%. | [optional] [default to java.math.BigDecimal]
**parPerUnit** | **java.math.BigDecimal** | Optional value used to scale accrued interest and coupon amounts only (not CleanPV), in addition to  currentNotional and units. If you do not set this field, the value is 1 and no amount changes.  A model that calculates the price from the cash flows, for example Discounting, includes the scaled coupons   in the PV and thus in the CleanPV. The CleanPV exclusion applies to a quoted price. | [optional] [default to java.math.BigDecimal]
**issueDate** | [**OffsetDateTime**](OffsetDateTime.md) | The date the bond was issued to the market. This may be after the StartDate (dated date) from which interest accrues, for example for agency mortgage-backed securities. The payment schedule is unchanged, but no coupon entitlement (ex-dividend) date can fall before this date: a buyer settling on the issue date is entitled to the first coupon, and accrued interest includes completed-but-unpaid coupons until their entitlement passes. | [optional] [default to OffsetDateTime]
**underlying** | [**LusidInstrument**](LusidInstrument.md) |  | [optional] [default to LusidInstrument]
**roundingConventions** | [**List&lt;RoundingConvention&gt;**](RoundingConvention.md) | Rounding conventions for analytics, if any. | [optional] [default to List<RoundingConvention>]
**assetBacked** | **Boolean** | If this flag is set to true, then the outstanding notional and principal repayments will be calculated based  on pool factors in the quote store. Usually AssetBacked bonds also require a RollConvention setting of   within the FlowConventions any given rates schedule (to ensure payment dates always happen on the same day  of the month) and US Agency MBSs with Pay Delay features also require their rates schedules to include an  ExDividendConfiguration to drive the lag between interest accrual and payment. | [optional] [default to Boolean]
**assetPoolIdentifier** | **String** | Identifier used to retrieve pool factor information about this bond from the quote store. This is typically  the bond&#39;s ISIN, but can also be ClientInternal. Please ensure you align the MarketDataKeyRule with the  correct Quote (Quote.ClientInternal.* or Quote.Isin.*) | [optional] [default to String]
**poolFactorFrequency** | **String** | Optional. How often the pool factor is applied on an asset-backed bond, as a whole number of months written  like \&quot;1M\&quot;, when that is more often than the bond pays. Each coupon period is cut into sub-periods of this  length. The principal, write-off and deferral flows follow the pool factor of each sub-period, and the coupon  is paid on the average pool factor of the sub-periods weighted by their year fractions. Leave it empty to  apply the pool factor once for each coupon period, as before. Only a fixed rate asset-backed bond with  explicit flow conventions accepts it. Valuation off the holding current face (MbsValuationUsingHoldingCurrentFace) is not supported with it yet. | [optional] [default to String]
**tradingConventions** | [**TradingConventions**](TradingConventions.md) |  | [optional] [default to TradingConventions]
**timeZoneConventions** | [**TimeZoneConventions**](TimeZoneConventions.md) |  | [optional] [default to TimeZoneConventions]

```java
import com.finbourne.lusid.model.ComplexBond;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable Map<String, String> Identifiers = new Map<String, String>();
@jakarta.annotation.Nullable String CalculationType = "example CalculationType";
@jakarta.annotation.Nullable List<Schedule> Schedules = new List<Schedule>();
@jakarta.annotation.Nullable java.math.BigDecimal OriginalIssuePrice = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal ParPerUnit = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable OffsetDateTime IssueDate = OffsetDateTime.now();
LusidInstrument Underlying = new LusidInstrument();
@jakarta.annotation.Nullable List<RoundingConvention> RoundingConventions = new List<RoundingConvention>();
@jakarta.annotation.Nullable Boolean AssetBacked = true;
@jakarta.annotation.Nullable String AssetPoolIdentifier = "example AssetPoolIdentifier";
@jakarta.annotation.Nullable String PoolFactorFrequency = "example PoolFactorFrequency";
TradingConventions TradingConventions = new TradingConventions();
TimeZoneConventions TimeZoneConventions = new TimeZoneConventions();


ComplexBond complexBondInstance = new ComplexBond()
    .Identifiers(Identifiers)
    .CalculationType(CalculationType)
    .Schedules(Schedules)
    .OriginalIssuePrice(OriginalIssuePrice)
    .ParPerUnit(ParPerUnit)
    .IssueDate(IssueDate)
    .Underlying(Underlying)
    .RoundingConventions(RoundingConventions)
    .AssetBacked(AssetBacked)
    .AssetPoolIdentifier(AssetPoolIdentifier)
    .PoolFactorFrequency(PoolFactorFrequency)
    .TradingConventions(TradingConventions)
    .TimeZoneConventions(TimeZoneConventions);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
