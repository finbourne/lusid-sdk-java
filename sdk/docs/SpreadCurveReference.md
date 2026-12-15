# com.finbourne.lusid.model.SpreadCurveReference
Names a stored spread curve (complex market data of type SpreadCurveData) to add to the rates curve that a  market data rule selects, and how much of it to add. Valuation and risk are then computed on the sum, for  the instruments the rule applies to.  The spread curve is found like any other complex market data: by market asset and scope, with the supplier,  price source and quote interval of the rule, latest effective date on or before the valuation date.  If it cannot be found, the valuation of the instruments the rule applies to fails. The curve the rule selects  is never used without its spread curves.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**marketAsset** | **String** | The market asset the spread curve is stored under, for example \&quot;Spread/USD/CORP-A\&quot;. | [default to String]
**dataScope** | **String** | The scope the spread curve is stored in. Optional and, if omitted, the data scope of the rule is used. | [optional] [default to String]
**scale** | **java.math.BigDecimal** | A multiplier applied to every spread of the curve before it is added. Optional and, if omitted, 1.  A scale of -1 subtracts the spread curve. It cannot be zero. | [optional] [default to java.math.BigDecimal]

```java
import com.finbourne.lusid.model.SpreadCurveReference;
import java.util.*;
import java.lang.System;
import java.net.URI;

String MarketAsset = "example MarketAsset";
@jakarta.annotation.Nullable String DataScope = "example DataScope";
@jakarta.annotation.Nullable java.math.BigDecimal Scale = new java.math.BigDecimal("100.00");


SpreadCurveReference spreadCurveReferenceInstance = new SpreadCurveReference()
    .MarketAsset(MarketAsset)
    .DataScope(DataScope)
    .Scale(Scale);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
