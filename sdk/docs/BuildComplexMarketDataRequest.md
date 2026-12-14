# com.finbourne.lusid.model.BuildComplexMarketDataRequest
Names a curve to build and read. The curve is named in one of two ways, and exactly one must be given:  by its stored identity (`marketDataId`), or by a recipe and a market data key (`recipeId` and `marketDataKey`).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**effectiveAt** | **String** | The effective datetime or cut label on which to build the curve. | [default to String]
**marketDataId** | [**ComplexMarketDataId**](ComplexMarketDataId.md) |  | [optional] [default to ComplexMarketDataId]
**recipeId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**marketDataKey** | **String** | The market data key a pricer would ask for, in full and without wildcards, for example \&quot;Rates.USD.USDOIS\&quot;.  Requires &#x60;recipeId&#x60;. | [optional] [default to String]
**marketDataOverrides** | [**MarketDataOverrides**](MarketDataOverrides.md) |  | [optional] [default to MarketDataOverrides]
**dates** | [**List&lt;OffsetDateTime&gt;**](OffsetDateTime.md) | Further dates at which to read the curve, beyond its own nodes, which are always returned.  Dates and tenors together may number at most 200. | [optional] [default to List<OffsetDateTime>]
**tenors** | **List&lt;String&gt;** | Further points at which to read the curve, as tenors from the curve&#39;s base date, for example \&quot;5Y\&quot;.  For more information on tenors, see [Specifying tenors in LUSID](https://support.lusid.com/docs/specifying-tenors-in-lusid)  Dates and tenors together may number at most 200. | [optional] [default to List<String>]
**options** | [**BuiltCurveReadOptions**](BuiltCurveReadOptions.md) |  | [optional] [default to BuiltCurveReadOptions]

```java
import com.finbourne.lusid.model.BuildComplexMarketDataRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

String EffectiveAt = "example EffectiveAt";
ComplexMarketDataId MarketDataId = new ComplexMarketDataId();
ResourceId RecipeId = new ResourceId();
@jakarta.annotation.Nullable String MarketDataKey = "example MarketDataKey";
MarketDataOverrides MarketDataOverrides = new MarketDataOverrides();
@jakarta.annotation.Nullable List<OffsetDateTime> Dates = new List<OffsetDateTime>();
@jakarta.annotation.Nullable List<String> Tenors = new List<String>();
BuiltCurveReadOptions Options = new BuiltCurveReadOptions();


BuildComplexMarketDataRequest buildComplexMarketDataRequestInstance = new BuildComplexMarketDataRequest()
    .EffectiveAt(EffectiveAt)
    .MarketDataId(MarketDataId)
    .RecipeId(RecipeId)
    .MarketDataKey(MarketDataKey)
    .MarketDataOverrides(MarketDataOverrides)
    .Dates(Dates)
    .Tenors(Tenors)
    .Options(Options);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
