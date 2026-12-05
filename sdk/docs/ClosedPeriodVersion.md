# com.finbourne.lusid.model.ClosedPeriodVersion

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**versionAsAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt at which this version was published. Querying with this asAt reads the Timeline as this version left it. | [optional] [default to OffsetDateTime]
**causes** | **List&lt;String&gt;** | Why this version was written. The available values are: Created, Reclosed, CloseAsAtsRaised, PredecessorReclosed, RecloseReverted, PredecessorReverted, PostCloseActivitiesChanged, Renamed, Confirmed, Unconfirmed, StatusChanged, PropertiesChanged, CloseAsAtsChanged, DeemedDisposalsChanged. All but Renamed, Confirmed, Unconfirmed, StatusChanged and PropertiesChanged change what the Closed Period contains. CloseAsAtsChanged is a change of cut-offs whose cause is not known. | [optional] [default to List<String>]
**cutOffs** | [**ClosedPeriodCutOffs**](ClosedPeriodCutOffs.md) |  | [optional] [default to ClosedPeriodCutOffs]
**status** | **String** | The status of the Closed Period. | [optional] [default to String]
**branchStatus** | **String** | The branch status of the closed period, e.g. Confirmed/Unconfirmed. | [optional] [default to String]
**displayName** | **String** | The name of the Closed Period. | [optional] [default to String]
**rootClosedPeriodId** | **String** | For a version written by a re-close, the Id of the Closed Period that was re-closed. | [optional] [default to String]
**reason** | **String** | For a version written by a re-close, the reason given for it. | [optional] [default to String]
**userId** | **String** | The Id of the user who made the change. | [optional] [default to String]
**requestId** | **String** | The Id of the request that made the change. | [optional] [default to String]

```java
import com.finbourne.lusid.model.ClosedPeriodVersion;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime VersionAsAt = OffsetDateTime.now();
@jakarta.annotation.Nullable List<String> Causes = new List<String>();
ClosedPeriodCutOffs CutOffs = new ClosedPeriodCutOffs();
@jakarta.annotation.Nullable String Status = "example Status";
@jakarta.annotation.Nullable String BranchStatus = "example BranchStatus";
@jakarta.annotation.Nullable String DisplayName = "example DisplayName";
@jakarta.annotation.Nullable String RootClosedPeriodId = "example RootClosedPeriodId";
@jakarta.annotation.Nullable String Reason = "example Reason";
@jakarta.annotation.Nullable String UserId = "example UserId";
@jakarta.annotation.Nullable String RequestId = "example RequestId";


ClosedPeriodVersion closedPeriodVersionInstance = new ClosedPeriodVersion()
    .VersionAsAt(VersionAsAt)
    .Causes(Causes)
    .CutOffs(CutOffs)
    .Status(Status)
    .BranchStatus(BranchStatus)
    .DisplayName(DisplayName)
    .RootClosedPeriodId(RootClosedPeriodId)
    .Reason(Reason)
    .UserId(UserId)
    .RequestId(RequestId);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
