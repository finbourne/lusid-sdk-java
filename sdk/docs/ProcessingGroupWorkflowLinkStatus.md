# com.finbourne.lusid.model.ProcessingGroupWorkflowLinkStatus
How the launcher on a Processing Group's workflow compares with the Processing Group.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | **String** | The state of the launcher that starts the Processing Group&#39;s workflow: NotLinked, WorkflowMissing, LauncherMissing, LauncherOutOfStep or InStep. | [optional] [default to String]
**message** | **String** | A short description of the state. | [optional] [default to String]
**differences** | **List&lt;String&gt;** | The parts of the launcher that differ from the Processing Group when it is out of step, such as its times, time zone or run-as user. | [optional] [default to List<String>]

```java
import com.finbourne.lusid.model.ProcessingGroupWorkflowLinkStatus;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String State = "example State";
@jakarta.annotation.Nullable String Message = "example Message";
@jakarta.annotation.Nullable List<String> Differences = new List<String>();


ProcessingGroupWorkflowLinkStatus processingGroupWorkflowLinkStatusInstance = new ProcessingGroupWorkflowLinkStatus()
    .State(State)
    .Message(Message)
    .Differences(Differences);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
