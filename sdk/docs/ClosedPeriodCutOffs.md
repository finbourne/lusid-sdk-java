# com.finbourne.lusid.model.ClosedPeriodCutOffs

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**asAtClosed** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt closed datetime for the Closed Period | [optional] [default to OffsetDateTime]
**holdingsAsAtClosedOverride** | [**OffsetDateTime**](OffsetDateTime.md) | The optional AsAtClosed Override to use for building holdings in the Closed Period. If not specified, the AsAtClosed on the Closed Period will be used. | [optional] [default to OffsetDateTime]
**valuationAsAtClosedOverride** | [**OffsetDateTime**](OffsetDateTime.md) | The optional AsAtClosed Override to use for performing valuations in the Closed Period. If not specified, the AsAtClosed on the Closed Period will be used. | [optional] [default to OffsetDateTime]

```java
import com.finbourne.lusid.model.ClosedPeriodCutOffs;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime AsAtClosed = OffsetDateTime.now();
@jakarta.annotation.Nullable OffsetDateTime HoldingsAsAtClosedOverride = OffsetDateTime.now();
@jakarta.annotation.Nullable OffsetDateTime ValuationAsAtClosedOverride = OffsetDateTime.now();


ClosedPeriodCutOffs closedPeriodCutOffsInstance = new ClosedPeriodCutOffs()
    .AsAtClosed(AsAtClosed)
    .HoldingsAsAtClosedOverride(HoldingsAsAtClosedOverride)
    .ValuationAsAtClosedOverride(ValuationAsAtClosedOverride);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
