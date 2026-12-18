# com.finbourne.lusid.model.RecResultReviewingInstance
The instance whose review a result is in, or was last in: the instance in review.adoptedBy when the result is adopted, otherwise the result's own instance.  Always populated. It does not change when that instance locks.  List everything in an instance's review, its own results and those it adopted, by review.reviewingInstance.instanceId.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instanceId** | [**RecInstanceId**](RecInstanceId.md) |  | [default to RecInstanceId]
**asAtInstantiated** | [**OffsetDateTime**](OffsetDateTime.md) | The asAtInstantiated of that instance. Filterable and sortable. | [default to OffsetDateTime]

```java
import com.finbourne.lusid.model.RecResultReviewingInstance;
import java.util.*;
import java.lang.System;
import java.net.URI;

RecInstanceId InstanceId = new RecInstanceId();
OffsetDateTime AsAtInstantiated = OffsetDateTime.now();


RecResultReviewingInstance recResultReviewingInstanceInstance = new RecResultReviewingInstance()
    .InstanceId(InstanceId)
    .AsAtInstantiated(AsAtInstantiated);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
