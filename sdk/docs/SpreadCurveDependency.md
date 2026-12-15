# com.finbourne.lusid.model.SpreadCurveDependency
For supplying a spread curve in the market data overrides of a valuation request.  A spread curve (complex market data of type SpreadCurveData) is added to a rates curve by a market data  rule that names it by market asset (see `spreadCurves` on MarketDataKeyRule and MarketDataSpecificRule).  When that rule reads the market data overrides, the spread curve it names is the override supplied under  a SpreadCurveDependency with the same market asset.  No instrument declares this dependency.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**marketAsset** | **String** | The market asset of the spread curve, as a market data rule names it, for example \&quot;Spread/USD/CORP-A\&quot;. | [default to String]
**date** | [**OffsetDateTime**](OffsetDateTime.md) | The effectiveDate of the entity that this is a dependency for.  Unless there is an obvious date this should be, like for a historic reset, then this is the valuation date. | [default to OffsetDateTime]

```java
import com.finbourne.lusid.model.SpreadCurveDependency;
import java.util.*;
import java.lang.System;
import java.net.URI;

String MarketAsset = "example MarketAsset";
OffsetDateTime Date = OffsetDateTime.now();


SpreadCurveDependency spreadCurveDependencyInstance = new SpreadCurveDependency()
    .MarketAsset(MarketAsset)
    .Date(Date);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
