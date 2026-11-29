# com.finbourne.lusid.model.FeeHoldingContribution

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**lusidInstrumentId** | **String** | The LUSID instrument identifier of the holding. | [default to String]
**subHoldingKey** | **String** | The holding&#39;s sub-holding keys as comma-separated key&#x3D;value pairs, or null when it has none. | [optional] [default to String]
**measure** | **String** | The measure read from the holding, MarketValue or NotionalExposure, prefixed with &#39;Previous.&#39; when read at the previous valuation point. | [default to String]
**amount** | **java.math.BigDecimal** | What the holding contributed to the calculation base, in the fund currency. For a share class fee this is the class&#39;s capital-ratio share of the holding&#39;s value. | [optional] [default to java.math.BigDecimal]

```java
import com.finbourne.lusid.model.FeeHoldingContribution;
import java.util.*;
import java.lang.System;
import java.net.URI;

String LusidInstrumentId = "example LusidInstrumentId";
@jakarta.annotation.Nullable String SubHoldingKey = "example SubHoldingKey";
String Measure = "example Measure";
java.math.BigDecimal Amount = new java.math.BigDecimal("100.00");


FeeHoldingContribution feeHoldingContributionInstance = new FeeHoldingContribution()
    .LusidInstrumentId(LusidInstrumentId)
    .SubHoldingKey(SubHoldingKey)
    .Measure(Measure)
    .Amount(Amount);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
