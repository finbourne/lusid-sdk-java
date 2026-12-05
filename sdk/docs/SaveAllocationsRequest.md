# com.finbourne.lusid.model.SaveAllocationsRequest
The request body for the SaveAllocations endpoint.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**placements** | [**List&lt;PlacementAllocationsToSave&gt;**](PlacementAllocationsToSave.md) | The placements to save allocations for, each with the full set of allocations it is to hold. | [default to List<PlacementAllocationsToSave>]

```java
import com.finbourne.lusid.model.SaveAllocationsRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

List<PlacementAllocationsToSave> Placements = new List<PlacementAllocationsToSave>();


SaveAllocationsRequest saveAllocationsRequestInstance = new SaveAllocationsRequest()
    .Placements(Placements);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
