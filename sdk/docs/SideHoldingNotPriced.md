# com.finbourne.lusid.model.SideHoldingNotPriced
A holding that the bid or offer side of a valuation point could not price, and why.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**side** | **String** | The side that could not be priced for the holding: Bid or Offer. | [default to String]
**instrument** | **String** | The holding&#39;s instrument, as its LUSID instrument id. | [default to String]
**units** | **java.math.BigDecimal** | The units held. | [default to java.math.BigDecimal]
**ruleStack** | **String** | The recipe&#39;s market rules the side&#39;s price was looked for in: bidMarketRules or offerMarketRules. | [default to String]
**reason** | **String** | Why the side could not be priced for the holding, naming the market data that was missing. | [default to String]

```java
import com.finbourne.lusid.model.SideHoldingNotPriced;
import java.util.*;
import java.lang.System;
import java.net.URI;

String Side = "example Side";
String Instrument = "example Instrument";
java.math.BigDecimal Units = new java.math.BigDecimal("100.00");
String RuleStack = "example RuleStack";
String Reason = "example Reason";


SideHoldingNotPriced sideHoldingNotPricedInstance = new SideHoldingNotPriced()
    .Side(Side)
    .Instrument(Instrument)
    .Units(Units)
    .RuleStack(RuleStack)
    .Reason(Reason);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
