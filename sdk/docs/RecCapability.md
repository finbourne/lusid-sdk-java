# com.finbourne.lusid.model.RecCapability
One operation that the calling user can try on a rec entity, with each of its two gates reported separately.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**permittedByStatus** | **Boolean** | True if the state of the rec permits the operation. The state can change before the caller tries the operation. | [default to Boolean]
**permittedByEntitlement** | **Boolean** | True if the calling user holds the entitlement action for the operation. | [default to Boolean]

```java
import com.finbourne.lusid.model.RecCapability;
import java.util.*;
import java.lang.System;
import java.net.URI;

Boolean PermittedByStatus = true;
Boolean PermittedByEntitlement = true;


RecCapability recCapabilityInstance = new RecCapability()
    .PermittedByStatus(PermittedByStatus)
    .PermittedByEntitlement(PermittedByEntitlement);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
