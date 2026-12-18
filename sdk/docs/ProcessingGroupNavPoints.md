# com.finbourne.lusid.model.ProcessingGroupNavPoints
The NAV points of a Processing Group in a window, each with the members due at it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**processingGroupId** | **String** | The internal identifier of the Processing Group, which does not change while the group exists and is not reused by a group deleted and created again with the same scope and code. Runs and history are keyed on it. | [optional] [default to String]
**values** | [**List&lt;ProcessingGroupNavPoint&gt;**](ProcessingGroupNavPoint.md) | The NAV points in the window, in order, each with the members due at it. | [optional] [default to List<ProcessingGroupNavPoint>]
**runsFrom** | [**OffsetDateTime**](OffsetDateTime.md) | The instant the Processing Group runs from: when it was created, or when its schedule, time zone, date exceptions, extra NAV points, member overrides, fund list, list exception filter, workflow or run-as user last changed. A scheduled run starts no NAV point before it. The read still returns earlier NAV points, which can be started by hand. | [optional] [default to OffsetDateTime]

```java
import com.finbourne.lusid.model.ProcessingGroupNavPoints;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String ProcessingGroupId = "example ProcessingGroupId";
@jakarta.annotation.Nullable List<ProcessingGroupNavPoint> Values = new List<ProcessingGroupNavPoint>();
@jakarta.annotation.Nullable OffsetDateTime RunsFrom = OffsetDateTime.now();


ProcessingGroupNavPoints processingGroupNavPointsInstance = new ProcessingGroupNavPoints()
    .ProcessingGroupId(ProcessingGroupId)
    .Values(Values)
    .RunsFrom(RunsFrom);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
