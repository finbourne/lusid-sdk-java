# com.finbourne.lusid.model.RecloseClosedPeriodRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**asAtClosed** | [**OffsetDateTime**](OffsetDateTime.md) | The new asAt closed datetime for the Closed Period. It must not be earlier than the current one, nor later than the latest asAt in LUSID. | [default to OffsetDateTime]
**holdingsAsAtClosedOverride** | [**OffsetDateTime**](OffsetDateTime.md) | The new AsAtClosed Override to use for building holdings in the Closed Period. If not specified, holdings use the AsAtClosed. The cut-off holdings read at must not move earlier, so leaving out an existing override is only valid if the AsAtClosed covers it. | [optional] [default to OffsetDateTime]
**valuationAsAtClosedOverride** | [**OffsetDateTime**](OffsetDateTime.md) | The new AsAtClosed Override to use for performing valuations in the Closed Period. If not specified, valuations use the AsAtClosed. The cut-off valuations read at must not move earlier, so leaving out an existing override is only valid if the AsAtClosed covers it. | [optional] [default to OffsetDateTime]
**reason** | **String** | An optional reason for the re-close, stored on every version of every Closed Period it changes. | [optional] [default to String]
**preview** | **Boolean** | When true, returns the changes the re-close would make without making them. Defaults to false. | [optional] [default to Boolean]

```java
import com.finbourne.lusid.model.RecloseClosedPeriodRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime AsAtClosed = OffsetDateTime.now();
@jakarta.annotation.Nullable OffsetDateTime HoldingsAsAtClosedOverride = OffsetDateTime.now();
@jakarta.annotation.Nullable OffsetDateTime ValuationAsAtClosedOverride = OffsetDateTime.now();
@jakarta.annotation.Nullable String Reason = "example Reason";
Boolean Preview = true;


RecloseClosedPeriodRequest recloseClosedPeriodRequestInstance = new RecloseClosedPeriodRequest()
    .AsAtClosed(AsAtClosed)
    .HoldingsAsAtClosedOverride(HoldingsAsAtClosedOverride)
    .ValuationAsAtClosedOverride(ValuationAsAtClosedOverride)
    .Reason(Reason)
    .Preview(Preview);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
