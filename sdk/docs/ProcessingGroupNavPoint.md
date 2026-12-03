# com.finbourne.lusid.model.ProcessingGroupNavPoint
One NAV point of a Processing Group with the members due at it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**navPoint** | [**OffsetDateTime**](OffsetDateTime.md) | The instant of the NAV point (UTC). | [optional] [default to OffsetDateTime]
**localDateTime** | **String** | The local date-time of the NAV point in the Processing Group&#39;s time zone (yyyy-MM-ddTHH:mm), or the UTC date-time for a group without times of day. | [optional] [default to String]
**navProductionStage** | **String** | The NAV production stage the NAV point produces: Estimate, Candidate or Final. | [optional] [default to String]
**valuationDate** | **String** | The valuation date of the NAV point: its local date in the Processing Group&#39;s time zone (yyyy-MM-dd). | [optional] [default to String]
**previousBusinessDate** | **String** | The business day before the valuation date (yyyy-MM-dd), by the holiday calendars of the schedule lines that give the NAV point (every line&#39;s for an extra NAV point or a member Add). Weekends are not business days. | [optional] [default to String]
**members** | [**List&lt;ProcessingGroupNavPointMember&gt;**](ProcessingGroupNavPointMember.md) | The members due at the NAV point: the fund list resolved at the point, less the list exception filter, less funds whose inception date is after the point, less member Removes, plus member Adds. Only funds the caller can read are returned. Can be empty. | [optional] [default to List<ProcessingGroupNavPointMember>]

```java
import com.finbourne.lusid.model.ProcessingGroupNavPoint;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime NavPoint = OffsetDateTime.now();
@jakarta.annotation.Nullable String LocalDateTime = "example LocalDateTime";
@jakarta.annotation.Nullable String NavProductionStage = "example NavProductionStage";
@jakarta.annotation.Nullable String ValuationDate = "example ValuationDate";
@jakarta.annotation.Nullable String PreviousBusinessDate = "example PreviousBusinessDate";
@jakarta.annotation.Nullable List<ProcessingGroupNavPointMember> Members = new List<ProcessingGroupNavPointMember>();


ProcessingGroupNavPoint processingGroupNavPointInstance = new ProcessingGroupNavPoint()
    .NavPoint(NavPoint)
    .LocalDateTime(LocalDateTime)
    .NavProductionStage(NavProductionStage)
    .ValuationDate(ValuationDate)
    .PreviousBusinessDate(PreviousBusinessDate)
    .Members(Members);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
