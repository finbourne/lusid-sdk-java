# com.finbourne.lusid.model.ProcessingGroupNavPoints
The NAV points of a Processing Group in a window, each with the members due at it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**processingGroupId** | **String** | The internal identifier of the Processing Group, which does not change while the group exists and is not reused by a group deleted and created again with the same scope and code. Runs and history are keyed on it. | [optional] [default to String]
**values** | [**List&lt;ProcessingGroupNavPoint&gt;**](ProcessingGroupNavPoint.md) | The NAV points in the window, in order, each with the members due at it. | [optional] [default to List<ProcessingGroupNavPoint>]

```java
import com.finbourne.lusid.model.ProcessingGroupNavPoints;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String ProcessingGroupId = "example ProcessingGroupId";
@jakarta.annotation.Nullable List<ProcessingGroupNavPoint> Values = new List<ProcessingGroupNavPoint>();


ProcessingGroupNavPoints processingGroupNavPointsInstance = new ProcessingGroupNavPoints()
    .ProcessingGroupId(ProcessingGroupId)
    .Values(Values);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
