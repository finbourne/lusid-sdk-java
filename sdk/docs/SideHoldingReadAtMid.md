# com.finbourne.lusid.model.SideHoldingReadAtMid
Market data a holding depends on that the bid or offer side of a valuation point read at its mid value, and why.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**side** | **String** | The side that read the mid value: Bid or Offer. | [default to String]
**instrument** | **String** | The holding&#39;s instrument, as its LUSID instrument id. | [default to String]
**units** | **java.math.BigDecimal** | The units held. | [default to java.math.BigDecimal]
**marketData** | **String** | The market data the side read at its mid value. | [default to String]
**reason** | **String** | Why the side read it at mid. UseMidPolicy: an instrument price the side&#39;s market rules did not find, taken from mid because the recipe&#39;s missing price policy for the side is UseMid. StackRuleOnMid: an instrument price found by a rule in the side&#39;s market rules that itself reads the mid field; stackRule says which. SpreadDerived: an instrument price derived from the mid price and a half spread (mid to one side) that a rule of quote type Spread in the side&#39;s market rules found; spread says how much. | [default to String]
**marketValue** | **java.math.BigDecimal** | The holding&#39;s market value on that side, in the fund&#39;s currency. Absent when the side did not value the holding. | [optional] [default to java.math.BigDecimal]
**stackRule** | **Integer** | The position, counted from one, of the rule in the side&#39;s market rules that read the mid field. Absent unless the reason is StackRuleOnMid. | [optional] [default to Integer]
**spread** | **java.math.BigDecimal** | The half spread (mid to one side) the side&#39;s price was derived with, as a fraction of the mid price: 0.005 is 0.5%, taken off the mid price on the bid side and added to it on the offer side. Absent unless the reason is SpreadDerived. | [optional] [default to java.math.BigDecimal]

```java
import com.finbourne.lusid.model.SideHoldingReadAtMid;
import java.util.*;
import java.lang.System;
import java.net.URI;

String Side = "example Side";
String Instrument = "example Instrument";
java.math.BigDecimal Units = new java.math.BigDecimal("100.00");
String MarketData = "example MarketData";
String Reason = "example Reason";
@jakarta.annotation.Nullable java.math.BigDecimal MarketValue = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable Integer StackRule = new Integer("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal Spread = new java.math.BigDecimal("100.00");


SideHoldingReadAtMid sideHoldingReadAtMidInstance = new SideHoldingReadAtMid()
    .Side(Side)
    .Instrument(Instrument)
    .Units(Units)
    .MarketData(MarketData)
    .Reason(Reason)
    .MarketValue(MarketValue)
    .StackRule(StackRule)
    .Spread(Spread);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
