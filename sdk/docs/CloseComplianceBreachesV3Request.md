# com.finbourne.lusid.model.CloseComplianceBreachesV3Request
Closes several compliance breaches, reporting the ones that could not be closed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ids** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | [default to List<ResourceId>]
**reason** | **String** |  | [optional] [default to String]

```java
import com.finbourne.lusid.model.CloseComplianceBreachesV3Request;
import java.util.*;
import java.lang.System;
import java.net.URI;

List<ResourceId> Ids = new List<ResourceId>();
@jakarta.annotation.Nullable String Reason = "example Reason";


CloseComplianceBreachesV3Request closeComplianceBreachesV3RequestInstance = new CloseComplianceBreachesV3Request()
    .Ids(Ids)
    .Reason(Reason);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
