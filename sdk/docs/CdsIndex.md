# com.finbourne.lusid.model.CdsIndex
LUSID representation of a Credit Default Swap Index (CDX).     This instrument has multiple legs, to see how legs are used in LUSID see [How does LUSID handle instrument legs?](https://support.lusid.com/docs/how-does-lusid-handle-instrument-legs).     | Leg Index | Leg Identifier | Description |  | --------- | -------------- | ----------- |  | 1 | ProtectionLeg | Payments made by the protection seller in the case of default across all CDS instruments in the index. |  | 2 | PremiumLeg | The premium payments made by the protection buyer across all CDS instruments in the index. |  | 3 | AdditionalPayments | Cash flows relating to any additional payments (optional). |

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**startDate** | [**OffsetDateTime**](OffsetDateTime.md) | The start date of the instrument. This is normally synonymous with the trade-date. | [default to OffsetDateTime]
**maturityDate** | [**OffsetDateTime**](OffsetDateTime.md) | The final maturity date of the instrument. This means the last date on which the instruments makes a payment of any amount.  For the avoidance of doubt, that is not necessarily prior to its last sensitivity date for the purposes of risk; e.g. instruments such as  Constant Maturity Swaps (CMS) often have sensitivities to rates that may well be observed or set prior to the maturity date, but refer to a termination date beyond it. | [default to OffsetDateTime]
**flowConventions** | [**CdsFlowConventions**](CdsFlowConventions.md) |  | [optional] [default to CdsFlowConventions]
**couponRate** | **java.math.BigDecimal** | The coupon rate paid on each payment date of the premium leg as a fraction of 100 percent, e.g. \&quot;0.05\&quot; meaning 500 basis points or 5%.  For a standard corporate CDS (North American) this must be either 100bps or 500bps. | [default to java.math.BigDecimal]
**identifiers** | **Map&lt;String, String&gt;** | External market codes and identifiers for the cds index, e.g. a RED code, BBG ID or ICE code. | [default to Map<String, String>]
**basket** | [**Basket**](Basket.md) |  | [optional] [default to Basket]
**conventionName** | [**FlowConventionName**](FlowConventionName.md) |  | [optional] [default to FlowConventionName]
**notional** | **java.math.BigDecimal** | The notional quantity that applies to both the premium and protection legs. | [default to java.math.BigDecimal]
**isNonStandard** | **Boolean** | By default IsNonStandard is false, and the contract follows the IMM convention: the roll and payment  frequencies must be 3M or 6M, and the start and maturity dates are rolled onto IMM dates  (the 20th of March, June, September or December).  If IsNonStandard&#x3D;true, the premium schedule uses the stated start and maturity dates. The payment  frequency can be any whole number of days, weeks, months, quarters, half-years or years, for example  1W, 1M or 4M. Term (T) and business-day (BD) frequencies are not accepted. The payment dates are  generated as for a fixed leg with a short front stub: backwards from the maturity, so a term that is not  a whole number of payment periods has a short first period. When the roll convention is a day of the  month (1 to 30) or EndOfMonth, each payment date falls on that day and the final period runs from the  last roll date to the maturity, for example a CDS on ABS paying on the 25th. Payments are adjusted to the  following business day. IMM and nth-weekday roll conventions are not accepted. | [optional] [default to Boolean]
**protectionDetailSpecification** | [**CdsProtectionDetailSpecification**](CdsProtectionDetailSpecification.md) |  | [optional] [default to CdsProtectionDetailSpecification]
**indexConvention** | [**IndexConvention**](IndexConvention.md) |  | [optional] [default to IndexConvention]
**indexConventionName** | [**FlowConventionName**](FlowConventionName.md) |  | [optional] [default to FlowConventionName]
**additionalPayments** | [**List&lt;AdditionalPayment&gt;**](AdditionalPayment.md) | Optional additional payments at a given date e.g. to level off an uneven swap.  The dates must be distinct and either all payments are Pay or all payments are Receive. | [optional] [default to List<AdditionalPayment>]
**timeZoneConventions** | [**TimeZoneConventions**](TimeZoneConventions.md) |  | [optional] [default to TimeZoneConventions]
**tradingConventions** | [**TradingConventions**](TradingConventions.md) |  | [optional] [default to TradingConventions]

```java
import com.finbourne.lusid.model.CdsIndex;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime StartDate = OffsetDateTime.now();
OffsetDateTime MaturityDate = OffsetDateTime.now();
CdsFlowConventions FlowConventions = new CdsFlowConventions();
java.math.BigDecimal CouponRate = new java.math.BigDecimal("100.00");
Map<String, String> Identifiers = new Map<String, String>();
Basket Basket = new Basket();
FlowConventionName ConventionName = new FlowConventionName();
java.math.BigDecimal Notional = new java.math.BigDecimal("100.00");
Boolean IsNonStandard = true;
CdsProtectionDetailSpecification ProtectionDetailSpecification = new CdsProtectionDetailSpecification();
IndexConvention IndexConvention = new IndexConvention();
FlowConventionName IndexConventionName = new FlowConventionName();
@jakarta.annotation.Nullable List<AdditionalPayment> AdditionalPayments = new List<AdditionalPayment>();
TimeZoneConventions TimeZoneConventions = new TimeZoneConventions();
TradingConventions TradingConventions = new TradingConventions();


CdsIndex cdsIndexInstance = new CdsIndex()
    .StartDate(StartDate)
    .MaturityDate(MaturityDate)
    .FlowConventions(FlowConventions)
    .CouponRate(CouponRate)
    .Identifiers(Identifiers)
    .Basket(Basket)
    .ConventionName(ConventionName)
    .Notional(Notional)
    .IsNonStandard(IsNonStandard)
    .ProtectionDetailSpecification(ProtectionDetailSpecification)
    .IndexConvention(IndexConvention)
    .IndexConventionName(IndexConventionName)
    .AdditionalPayments(AdditionalPayments)
    .TimeZoneConventions(TimeZoneConventions)
    .TradingConventions(TradingConventions);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
