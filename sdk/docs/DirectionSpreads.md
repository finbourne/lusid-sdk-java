# com.finbourne.lusid.model.DirectionSpreads
The tiers of spread for one direction of net cashflow and what their bounds measure.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**basis** | **String** | What the tier bounds measure: Amount, the size of the net cashflow in the fund currency; PctOfNav, the net cashflow as a percentage of the previous valuation point&#39;s NAV; or DilutionOfNav, the dilution of NAV the net cashflow causes as a percentage of the previous valuation point&#39;s NAV, which is the flow&#39;s size times the fund&#39;s spread from its struck NAV to the side the flow trades at including notional dealing costs, as a proportion of that side. A DilutionOfNav direction needs every active NAV type&#39;s valuation recipe to publish that side including notional dealing costs, so it needs bid or ask market rules and a notional dealing cost table. PctOfNav and DilutionOfNav tiers match nothing when there is no previous NAV. Available values: Amount, PctOfNav, DilutionOfNav. | [default to String]
**tiers** | [**List&lt;SwingSpreadTier&gt;**](SwingSpreadTier.md) | The tiers, in ascending order. Each starts where the previous one ends, and only the last is unbounded above. The first tier&#39;s lower bound is the threshold: a flow at or below it does not swing. | [default to List<SwingSpreadTier>]

```java
import com.finbourne.lusid.model.DirectionSpreads;
import java.util.*;
import java.lang.System;
import java.net.URI;

String Basis = "example Basis";
List<SwingSpreadTier> Tiers = new List<SwingSpreadTier>();


DirectionSpreads directionSpreadsInstance = new DirectionSpreads()
    .Basis(Basis)
    .Tiers(Tiers);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
