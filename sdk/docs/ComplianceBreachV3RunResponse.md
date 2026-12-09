# com.finbourne.lusid.model.ComplianceBreachV3RunResponse
One compliance run that saw a breach: the run, the instant it evaluated at, and the result it had for the breach's  rule, portfolio and group.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**runId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**evaluatedAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**result** | **String** | Available values: Success, Warning, Failure. | [optional] [default to String]

```java
import com.finbourne.lusid.model.ComplianceBreachV3RunResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId RunId = new ResourceId();
OffsetDateTime EvaluatedAt = OffsetDateTime.now();
@jakarta.annotation.Nullable String Result = "example Result";


ComplianceBreachV3RunResponse complianceBreachV3RunResponseInstance = new ComplianceBreachV3RunResponse()
    .RunId(RunId)
    .EvaluatedAt(EvaluatedAt)
    .Result(Result);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
