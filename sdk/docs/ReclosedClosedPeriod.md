# com.finbourne.lusid.model.ReclosedClosedPeriod

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**closedPeriodId** | **String** | The unique Id of the Closed Period. The ClosedPeriodId, together with the Timeline Scope and Code, uniquely identifies a Closed Period | [optional] [default to String]
**cause** | **String** | Why the Closed Period is versioned. The available values are: Reclosed, CloseAsAtsRaised, PredecessorReclosed. | [optional] [default to String]
**before** | [**ClosedPeriodCutOffs**](ClosedPeriodCutOffs.md) |  | [optional] [default to ClosedPeriodCutOffs]
**after** | [**ClosedPeriodCutOffs**](ClosedPeriodCutOffs.md) |  | [optional] [default to ClosedPeriodCutOffs]

```java
import com.finbourne.lusid.model.ReclosedClosedPeriod;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String ClosedPeriodId = "example ClosedPeriodId";
@jakarta.annotation.Nullable String Cause = "example Cause";
ClosedPeriodCutOffs Before = new ClosedPeriodCutOffs();
ClosedPeriodCutOffs After = new ClosedPeriodCutOffs();


ReclosedClosedPeriod reclosedClosedPeriodInstance = new ReclosedClosedPeriod()
    .ClosedPeriodId(ClosedPeriodId)
    .Cause(Cause)
    .Before(Before)
    .After(After);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
