# com.finbourne.lusid.model.ProcessingGroupMemberOverride
A member override of a Processing Group: for one fund and NAV type, an extra NAV point (Add) or a NAV point the  member is left out of (Remove), at a local date and optional time in the group's time zone.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fundScope** | **String** | The scope of the fund. | [default to String]
**fundCode** | **String** | The code of the fund. | [default to String]
**navTypeCode** | **String** | The code of the fund&#39;s NAV type, e.g. Official. Together with the fund it is the member. | [default to String]
**_localDate** | **String** | The local date (yyyy-MM-dd) in the group&#39;s time zone. | [default to String]
**_localTime** | **String** | The local time (HH:mm) in the group&#39;s time zone. Required for an Add on a group with times of day. Without it a  Remove leaves the member out at every NAV point on the local date; a group without times of day takes no time. | [optional] [default to String]
**action** | **String** | Add (the member gets an extra NAV point, at which only the members added there are due) or Remove (the member  is left out; the point must be scheduled). Available values: Add, Remove. | [default to String]
**navProductionStage** | **String** | The NAV production stage an Add&#39;s NAV point produces: Estimate, Candidate or Final. Defaults to Estimate. Only an  Add takes one. Available values: Estimate, Candidate, Final. | [optional] [default to String]

```java
import com.finbourne.lusid.model.ProcessingGroupMemberOverride;
import java.util.*;
import java.lang.System;
import java.net.URI;

String FundScope = "example FundScope";
String FundCode = "example FundCode";
String NavTypeCode = "example NavTypeCode";
String LocalDate = "example LocalDate";
@jakarta.annotation.Nullable String LocalTime = "example LocalTime";
String Action = "example Action";
@jakarta.annotation.Nullable String NavProductionStage = "example NavProductionStage";


ProcessingGroupMemberOverride processingGroupMemberOverrideInstance = new ProcessingGroupMemberOverride()
    .FundScope(FundScope)
    .FundCode(FundCode)
    .NavTypeCode(NavTypeCode)
    .LocalDate(LocalDate)
    .LocalTime(LocalTime)
    .Action(Action)
    .NavProductionStage(NavProductionStage);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
