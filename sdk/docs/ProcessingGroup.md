# com.finbourne.lusid.model.ProcessingGroup

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | [**URI**](URI.md) | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. | [optional] [default to URI]
**id** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**displayName** | **String** | The name of the Processing Group. | [optional] [default to String]
**description** | **String** | A description for the Processing Group. | [optional] [default to String]
**schedule** | [**ProcessingGroupSchedule**](ProcessingGroupSchedule.md) |  | [optional] [default to ProcessingGroupSchedule]
**scheduleLines** | [**List&lt;ProcessingGroupSchedule&gt;**](ProcessingGroupSchedule.md) | The schedule lines of the Processing Group, each with its own effectiveFrom / effectiveAt, dates rule, times of day and NAV production stage. Their NAV points are unioned, and the same instant from two lines counts once, at the more advanced NAV production stage. Give either this or schedule, not both. | [optional] [default to List<ProcessingGroupSchedule>]
**timeZone** | **String** | The IANA time zone (tzdb id, e.g. Europe/London) the times of day of every schedule line are local to. Required when the schedule lines have times of day; without them each date runs at UTC midnight. Defaults to the time zone of schedule when that is given. | [optional] [default to String]
**dateExceptions** | **List&lt;String&gt;** | Local dates (yyyy-MM-dd) in the time zone on which the Processing Group does not run, and, on a group with times of day, local date-times (yyyy-MM-ddTHH:mm) of single NAV points it skips. A date-time must match a scheduled NAV point. Defaults to the date exceptions of schedule when that is given. | [optional] [default to List<String>]
**extraNavPoints** | [**List&lt;ProcessingGroupExtraNavPoint&gt;**](ProcessingGroupExtraNavPoint.md) | One-off NAV points the Processing Group runs at in addition to its schedule lines, e.g. 24 December also at 16:00. Each must not already be scheduled. | [optional] [default to List<ProcessingGroupExtraNavPoint>]
**memberOverrides** | [**List&lt;ProcessingGroupMemberOverride&gt;**](ProcessingGroupMemberOverride.md) | Member-level changes to the NAV points, each for one fund and NAV type at a local date and optional time in the time zone. An Add gives the member an extra NAV point, at which only the members added there are due, and still adds it where a date exception removes the point for everyone. A Remove leaves the member out at that point, or at every point on the local date when no time is given. The fund and NAV type must be a member of the group on the date, a Remove must remove a scheduled NAV point, and one member and point can have only one override. | [optional] [default to List<ProcessingGroupMemberOverride>]
**referenceListId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**workflowId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**resolvedReferenceList** | [**ReferenceList**](ReferenceList.md) |  | [optional] [default to ReferenceList]
**runAsUserId** | **String** | The id of the user every run the Processing Group starts executes as, typically a service user. Required while a workflow is linked, and cannot be removed while one is. | [optional] [default to String]
**listExceptionFilter** | **String** | A filter selecting reference list items to exclude whenever this Processing Group resolves its reference list. Optional. | [optional] [default to String]
**version** | [**Version**](Version.md) |  | [optional] [default to Version]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]

```java
import com.finbourne.lusid.model.ProcessingGroup;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable URI Href = URI.create("http://example.com/Href");
ResourceId Id = new ResourceId();
@jakarta.annotation.Nullable String DisplayName = "example DisplayName";
@jakarta.annotation.Nullable String Description = "example Description";
ProcessingGroupSchedule Schedule = new ProcessingGroupSchedule();
@jakarta.annotation.Nullable List<ProcessingGroupSchedule> ScheduleLines = new List<ProcessingGroupSchedule>();
@jakarta.annotation.Nullable String TimeZone = "example TimeZone";
@jakarta.annotation.Nullable List<String> DateExceptions = new List<String>();
@jakarta.annotation.Nullable List<ProcessingGroupExtraNavPoint> ExtraNavPoints = new List<ProcessingGroupExtraNavPoint>();
@jakarta.annotation.Nullable List<ProcessingGroupMemberOverride> MemberOverrides = new List<ProcessingGroupMemberOverride>();
ResourceId ReferenceListId = new ResourceId();
ResourceId WorkflowId = new ResourceId();
ReferenceList ResolvedReferenceList = new ReferenceList();
@jakarta.annotation.Nullable String RunAsUserId = "example RunAsUserId";
@jakarta.annotation.Nullable String ListExceptionFilter = "example ListExceptionFilter";
Version Version = new Version();
@jakarta.annotation.Nullable List<Link> Links = new List<Link>();


ProcessingGroup processingGroupInstance = new ProcessingGroup()
    .Href(Href)
    .Id(Id)
    .DisplayName(DisplayName)
    .Description(Description)
    .Schedule(Schedule)
    .ScheduleLines(ScheduleLines)
    .TimeZone(TimeZone)
    .DateExceptions(DateExceptions)
    .ExtraNavPoints(ExtraNavPoints)
    .MemberOverrides(MemberOverrides)
    .ReferenceListId(ReferenceListId)
    .WorkflowId(WorkflowId)
    .ResolvedReferenceList(ResolvedReferenceList)
    .RunAsUserId(RunAsUserId)
    .ListExceptionFilter(ListExceptionFilter)
    .Version(Version)
    .Links(Links);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
