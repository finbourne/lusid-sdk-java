# com.finbourne.lusid.model.ProcessingGroupExtraNavPoint
A one-off NAV point of a Processing Group, in addition to its schedule lines.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**localDateTime** | **String** | The local date-time of the NAV point, as yyyy-MM-ddTHH:mm in the group&#39;s time zone on a group with  TimesOfDay, or the date (yyyy-MM-dd, run at UTC midnight) on a group without. | [default to String]
**navProductionStage** | **String** | The NAV production stage the point produces: Estimate, Candidate or Final. Defaults to Estimate. Available values: Estimate, Candidate, Final. | [optional] [default to String]

```java
import com.finbourne.lusid.model.ProcessingGroupExtraNavPoint;
import java.util.*;
import java.lang.System;
import java.net.URI;

String LocalDateTime = "example LocalDateTime";
@jakarta.annotation.Nullable String NavProductionStage = "example NavProductionStage";


ProcessingGroupExtraNavPoint processingGroupExtraNavPointInstance = new ProcessingGroupExtraNavPoint()
    .LocalDateTime(LocalDateTime)
    .NavProductionStage(NavProductionStage);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
