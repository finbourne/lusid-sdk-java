# com.finbourne.lusid.model.OddLotSalePurchaseEvent
Odd Lot Sale/Purchase Event (ODLT): a voluntary offer under which the holder of an odd lot may sell the  instructed units to the issuer for cash (a CashOfferElection, usually one per holding-size band with its own  price), buy extra units of the same instrument from the issuer to round the holding up (the SubscribeElection at  buyUpPrice), or lapse (the LapseElection, always the default).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**paymentDate** | [**OffsetDateTime**](OffsetDateTime.md) | The date on which the sale cash, or the buy-up cash and units, settle.  This is a required field, unless otherwise supplied via \&quot;EventDateStamps\&quot; in  the instrument event upsert request. | [optional] [default to OffsetDateTime]
**marketDeadlineDate** | [**OffsetDateTime**](OffsetDateTime.md) | The issuer&#39;s deadline for instructions, and the entitlement date. Must be on or before PaymentDate.  This is a required field, unless otherwise supplied via \&quot;EventDateStamps\&quot; in  the instrument event upsert request. | [optional] [default to OffsetDateTime]
**responseDeadlineDate** | [**OffsetDateTime**](OffsetDateTime.md) | The account servicer&#39;s deadline for instructions. Optional; when set, must be on or before  MarketDeadlineDate. Defaults to MarketDeadlineDate when not supplied. | [optional] [default to OffsetDateTime]
**prorationRate** | **java.math.BigDecimal** | The fraction of the instructed quantity the issuer accepts on every election without its own rate in  ElectionProrationRates. Defaults to 1. Must be greater than 0 and less than or equal to 1. | [optional] [default to java.math.BigDecimal]
**electionProrationRates** | [**List&lt;ElectionProrationRate&gt;**](ElectionProrationRate.md) | Optional proration rate per option, keyed by election key. An entry overrides ProrationRate for that  election; an option without an entry uses ProrationRate. Each key must name a CashOfferElection or  SubscribeElection of this event, once, with a rate greater than 0 and less than or equal to 1. | [optional] [default to List<ElectionProrationRate>]
**cashOfferElections** | [**List&lt;CashOfferElection&gt;**](CashOfferElection.md) | The sale options, one per price offered (usually one per holding-size band). The holder sells the instructed  units to the issuer at the election&#39;s cashOfferPrice per unit. A cashOfferPrice of zero means the price is not  yet announced; the event is then Incomplete and no sale is generated until a re-upsert supplies it.    - None may be the default, and at most one election on the event may be chosen.    - At least one CashOfferElection or SubscribeElection must be supplied. | [optional] [default to List<CashOfferElection>]
**subscribeElections** | [**List&lt;SubscribeElection&gt;**](SubscribeElection.md) | The buy-up option, at most one. The holder buys the instructed number of extra units of the same instrument  from the issuer at BuyUpPrice. May not be the default. | [optional] [default to List<SubscribeElection>]
**buyUpPrice** | **java.math.BigDecimal** | Money per unit the holder pays on the buy-up, in BuyUpCurrency. Optional; zero or more when set. Null or zero  means the price is not yet announced, so the event is Incomplete and no buy-up is generated. Must be null  when there is no SubscribeElection. | [optional] [default to java.math.BigDecimal]
**buyUpCurrency** | **String** | The currency of the buy-up price. Required when a SubscribeElection is supplied; must be null otherwise. | [optional] [default to String]
**lapseElections** | [**List&lt;LapseElection&gt;**](LapseElection.md) | The lapse option. Exactly one must be supplied, and it must be the default. | [optional] [default to List<LapseElection>]

```java
import com.finbourne.lusid.model.OddLotSalePurchaseEvent;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime PaymentDate = OffsetDateTime.now();
OffsetDateTime MarketDeadlineDate = OffsetDateTime.now();
@jakarta.annotation.Nullable OffsetDateTime ResponseDeadlineDate = OffsetDateTime.now();
java.math.BigDecimal ProrationRate = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable List<ElectionProrationRate> ElectionProrationRates = new List<ElectionProrationRate>();
@jakarta.annotation.Nullable List<CashOfferElection> CashOfferElections = new List<CashOfferElection>();
@jakarta.annotation.Nullable List<SubscribeElection> SubscribeElections = new List<SubscribeElection>();
@jakarta.annotation.Nullable java.math.BigDecimal BuyUpPrice = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable String BuyUpCurrency = "example BuyUpCurrency";
@jakarta.annotation.Nullable List<LapseElection> LapseElections = new List<LapseElection>();


OddLotSalePurchaseEvent oddLotSalePurchaseEventInstance = new OddLotSalePurchaseEvent()
    .PaymentDate(PaymentDate)
    .MarketDeadlineDate(MarketDeadlineDate)
    .ResponseDeadlineDate(ResponseDeadlineDate)
    .ProrationRate(ProrationRate)
    .ElectionProrationRates(ElectionProrationRates)
    .CashOfferElections(CashOfferElections)
    .SubscribeElections(SubscribeElections)
    .BuyUpPrice(BuyUpPrice)
    .BuyUpCurrency(BuyUpCurrency)
    .LapseElections(LapseElections);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
