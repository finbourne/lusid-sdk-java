# com.finbourne.lusid.model.RecReviewPreviousInstances
Whether a run takes over the review of open exceptions that earlier, locked instances left behind.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**adoptAndReviewOpenExceptions** | **Boolean** | Whether each run adopts the open exceptions that earlier, locked instances left behind. An adopted result stays a result of its own instance. The adopting run sets its review status to Required, and the result set of the same rec type counts it in its adopted counts and its review counts. | [default to Boolean]
**recTypes** | **List&lt;String&gt;** | The rec types whose runs adopt. Each must be a rec type the definition reconciles. Null or empty means every rec type of the definition. | [optional] [default to List<String>]

```java
import com.finbourne.lusid.model.RecReviewPreviousInstances;
import java.util.*;
import java.lang.System;
import java.net.URI;

Boolean AdoptAndReviewOpenExceptions = true;
@jakarta.annotation.Nullable List<String> RecTypes = new List<String>();


RecReviewPreviousInstances recReviewPreviousInstancesInstance = new RecReviewPreviousInstances()
    .AdoptAndReviewOpenExceptions(AdoptAndReviewOpenExceptions)
    .RecTypes(RecTypes);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
