# com.finbourne.lusid.model.RecloseClosedPeriodResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**versionAsAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt at which every version the re-close wrote was published. Null for a preview, or when nothing changed. | [optional] [default to OffsetDateTime]
**changes** | [**List&lt;ReclosedClosedPeriod&gt;**](ReclosedClosedPeriod.md) | Every Closed Period the re-close versions, in effective order: the one re-closed, each later one whose cut-offs it raised, and the first one after those, whose cut-offs are unchanged but whose activity moves back into the re-closed periods. | [optional] [default to List<ReclosedClosedPeriod>]

```java
import com.finbourne.lusid.model.RecloseClosedPeriodResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable OffsetDateTime VersionAsAt = OffsetDateTime.now();
@jakarta.annotation.Nullable List<ReclosedClosedPeriod> Changes = new List<ReclosedClosedPeriod>();


RecloseClosedPeriodResponse recloseClosedPeriodResponseInstance = new RecloseClosedPeriodResponse()
    .VersionAsAt(VersionAsAt)
    .Changes(Changes);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
