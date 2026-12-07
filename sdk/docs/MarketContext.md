# com.finbourne.lusid.model.MarketContext
Market context node. This defines how LUSID processes parts of a request that require resolution of market data such as instrument prices or  Fx rates. It controls where the data is loaded from and which sources take precedence.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**marketRules** | [**List&lt;MarketDataKeyRule&gt;**](MarketDataKeyRule.md) | The set of rules that define how to resolve particular use cases. These can be relatively general or specific in nature.  Nominally any number are possible and will be processed in order where applicable. However, there is evidently a potential  for increased computational cost where many rules must be applied to resolve data. Ensuring that portfolios are structured in  such a way as to reduce the number of rules required is therefore sensible. | [optional] [default to List<MarketDataKeyRule>]
**suppliers** | [**MarketContextSuppliers**](MarketContextSuppliers.md) |  | [optional] [default to MarketContextSuppliers]
**options** | [**MarketOptions**](MarketOptions.md) |  | [optional] [default to MarketOptions]
**specificRules** | [**List&lt;MarketDataSpecificRule&gt;**](MarketDataSpecificRule.md) | Extends market data key rules to be able to catch dependencies depending on where the dependency comes from, as opposed to what the dependency is asking for.  Using two specific rules, one could instruct rates curves requested by bonds to be retrieved from a different scope than rates curves requested by swaps.  WARNING: The use of specific rules impacts performance. Where possible, one should use MarketDataKeyRules only. | [optional] [default to List<MarketDataSpecificRule>]
**groupedMarketRules** | [**List&lt;GroupOfMarketDataKeyRules&gt;**](GroupOfMarketDataKeyRules.md) | The list of groups of rules that will be used in market data resolution.  Rules given within a group will, if the group is being used to resolve data,  all be applied with the results of those individual resolution attempts combined into a single result.  The method for combining results is determined by the operation detailed in the GroupOfMarketDataKeyRules.     Notes:  - When resolving MarketData, MarketRules will be applied first followed by GroupedMarketRules  if data could not be found using only the MarketRules provided.  - GroupedMarketRules can only be used for resolving data from the QuoteStore.     Caution: As every rule in a given group will be applied in resolution if the group is applied,  groups are computationally expensive for market data resolution.  Therefore, heuristically, rule groups should be kept as small as possible. | [optional] [default to List<GroupOfMarketDataKeyRules>]
**bidMarketRules** | [**List&lt;MarketDataKeyRule&gt;**](MarketDataKeyRule.md) | An optional, separate set of market data key rules for the bid side of a valuation, used when a bid  result is requested (a Valuation/PV address key with the PricingBasis option set to Bid) or the recipe&#39;s  pricing basis (MarketOptions.PricingBasis) is Bid. When supplied,  instrument prices (Price, DirtyPrice and ForwardPrice quotes) are resolved from these rules only, and are  reported as missing if none of them finds the price; rates curves and volatility surfaces are taken from  these rules where one of them matches, and from the market rules otherwise; FX rates, fixings and resets  always come from the market rules. Each rule reads the quote field it is written with. When omitted, the  bid side re-targets the instrument price rules in MarketRules onto the bid field, as before.  A rule whose quote type is Spread derives the price instead of reading it: where such a rule finds a quote for the instrument, the bid price is the mid price less that quote&#39;s value, taken as a fraction of the mid price (0.005 is 0.5%), and the offer price is the mid price plus it. The quote is the half spread, the distance from mid to one side, and not the whole spread from bid to offer. It is found through the rule&#39;s quote interval as any other quote is, so a spread loaded once is used on later days for as long as the interval reaches back to it. | [optional] [default to List<MarketDataKeyRule>]
**offerMarketRules** | [**List&lt;MarketDataKeyRule&gt;**](MarketDataKeyRule.md) | An optional, separate set of market data key rules for the offer (ask) side of a valuation, used when an  ask result is requested (a Valuation/PV address key with the PricingBasis option set to Ask) or the recipe&#39;s  pricing basis (MarketOptions.PricingBasis) is Ask. Resolved in the  same way as BidMarketRules. When omitted, the offer side re-targets the instrument price rules in  MarketRules onto the ask field, as before. | [optional] [default to List<MarketDataKeyRule>]
**bidMissingPricePolicy** | **String** | What the bid side does with an instrument price that none of the BidMarketRules finds. Fail (the default): the bid side has no price for that instrument, and so no bid value for the holding. UseMid: the bid side takes the instrument&#39;s mid price from the same valuation; a fund&#39;s valuation point then lists each holding priced this way on its pricing methodology audit. A mid rule written in BidMarketRules itself still applies first. Only instrument prices are affected: curves and volatility surfaces already fall back to the market rules. Available values: Fail, UseMid. | [optional] [default to String]
**offerMissingPricePolicy** | **String** | What the offer (ask) side does with an instrument price that none of the OfferMarketRules finds. Fail (the default) or UseMid, as for BidMissingPricePolicy. Available values: Fail, UseMid. | [optional] [default to String]
**shortPositionSidePolicy** | **String** | How a fund&#39;s bid and offer prices treat a short instrument position. SuppressSides (the default): no bid or offer price is published while the fund holds a short instrument position. OppositeSide: each short takes the side of the trade that would close or grow it, so the bid (exit) side values a short at its ask value and charges it the buy notional dealing cost, and the offer (entry) side values it at its bid value and charges it the sell notional dealing cost. Long positions, cash and pending settlements are unaffected, and so is the swing direction, which follows the net capital flow. The policy also applies to a valuation struck on one side of the quote (a recipe or fund NAV type whose pricing basis is Bid or Ask): under SuppressSides such a strike is refused while the fund holds a short instrument position, and under OppositeSide each short is priced at the other side, ask on a bid strike and bid on an ask strike. Only the price moves, so the short&#39;s market value and unrealised gain follow it, while its accrued interest and FX rates are unchanged. A bid or offer specific rule filtered to short positions can still be written by hand to change the field a short&#39;s side price is read from, but it does not replace this policy: under SuppressSides no bid or offer price is published while the fund holds a short, whatever the rules read. Available values: SuppressSides, OppositeSide. | [optional] [default to String]
**bidGroupedMarketRules** | [**List&lt;GroupOfMarketDataKeyRules&gt;**](GroupOfMarketDataKeyRules.md) | Groups of market data key rules for the bid side of a valuation, resolved after the BidMarketRules in the way GroupedMarketRules are resolved after MarketRules: every rule in a group is applied and the results combined by the group&#39;s operation, so FirstMaximum across two data scopes gives the best bid. Each rule reads the quote field it is written with. Like GroupedMarketRules, they can only resolve data from the quote store. The bid side has its own rules when either BidMarketRules or BidGroupedMarketRules is given. | [optional] [default to List<GroupOfMarketDataKeyRules>]
**offerGroupedMarketRules** | [**List&lt;GroupOfMarketDataKeyRules&gt;**](GroupOfMarketDataKeyRules.md) | Groups of market data key rules for the offer (ask) side of a valuation, resolved after the OfferMarketRules. As for BidGroupedMarketRules; FirstMinimum across two data scopes gives the best offer. | [optional] [default to List<GroupOfMarketDataKeyRules>]
**bidSpecificRules** | [**List&lt;MarketDataSpecificRule&gt;**](MarketDataSpecificRule.md) | Market data specific rules for the bid side of a valuation: rules of the bid side that apply only to dependencies requested by instruments matching the rule&#39;s filter, such as an instrument type. They are tried before the BidMarketRules for an instrument they are filtered to, as SpecificRules are tried before MarketRules, and each reads the quote field it is written with, so a rule filtered to one instrument type can read the mid field while every other holding stays on the bid. The use of specific rules impacts performance. | [optional] [default to List<MarketDataSpecificRule>]
**offerSpecificRules** | [**List&lt;MarketDataSpecificRule&gt;**](MarketDataSpecificRule.md) | Market data specific rules for the offer (ask) side of a valuation. As for BidSpecificRules. | [optional] [default to List<MarketDataSpecificRule>]

```java
import com.finbourne.lusid.model.MarketContext;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable List<MarketDataKeyRule> MarketRules = new List<MarketDataKeyRule>();
@jakarta.annotation.Nullable MarketContextSuppliers Suppliers = new MarketContextSuppliers();
MarketOptions Options = new MarketOptions();
@jakarta.annotation.Nullable List<MarketDataSpecificRule> SpecificRules = new List<MarketDataSpecificRule>();
@jakarta.annotation.Nullable List<GroupOfMarketDataKeyRules> GroupedMarketRules = new List<GroupOfMarketDataKeyRules>();
@jakarta.annotation.Nullable List<MarketDataKeyRule> BidMarketRules = new List<MarketDataKeyRule>();
@jakarta.annotation.Nullable List<MarketDataKeyRule> OfferMarketRules = new List<MarketDataKeyRule>();
@jakarta.annotation.Nullable String BidMissingPricePolicy = "example BidMissingPricePolicy";
@jakarta.annotation.Nullable String OfferMissingPricePolicy = "example OfferMissingPricePolicy";
@jakarta.annotation.Nullable String ShortPositionSidePolicy = "example ShortPositionSidePolicy";
@jakarta.annotation.Nullable List<GroupOfMarketDataKeyRules> BidGroupedMarketRules = new List<GroupOfMarketDataKeyRules>();
@jakarta.annotation.Nullable List<GroupOfMarketDataKeyRules> OfferGroupedMarketRules = new List<GroupOfMarketDataKeyRules>();
@jakarta.annotation.Nullable List<MarketDataSpecificRule> BidSpecificRules = new List<MarketDataSpecificRule>();
@jakarta.annotation.Nullable List<MarketDataSpecificRule> OfferSpecificRules = new List<MarketDataSpecificRule>();


MarketContext marketContextInstance = new MarketContext()
    .MarketRules(MarketRules)
    .Suppliers(Suppliers)
    .Options(Options)
    .SpecificRules(SpecificRules)
    .GroupedMarketRules(GroupedMarketRules)
    .BidMarketRules(BidMarketRules)
    .OfferMarketRules(OfferMarketRules)
    .BidMissingPricePolicy(BidMissingPricePolicy)
    .OfferMissingPricePolicy(OfferMissingPricePolicy)
    .ShortPositionSidePolicy(ShortPositionSidePolicy)
    .BidGroupedMarketRules(BidGroupedMarketRules)
    .OfferGroupedMarketRules(OfferGroupedMarketRules)
    .BidSpecificRules(BidSpecificRules)
    .OfferSpecificRules(OfferSpecificRules);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
