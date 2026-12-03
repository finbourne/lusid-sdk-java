# com.finbourne.lusid.model.ProcessingGroupNavPointMember
A member due at a NAV point: a fund and the code of one of its NAV types.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fundId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**navTypeCode** | **String** | The code of the fund&#39;s NAV type the member runs, always a concrete code. | [optional] [default to String]

```java
import com.finbourne.lusid.model.ProcessingGroupNavPointMember;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId FundId = new ResourceId();
@jakarta.annotation.Nullable String NavTypeCode = "example NavTypeCode";


ProcessingGroupNavPointMember processingGroupNavPointMemberInstance = new ProcessingGroupNavPointMember()
    .FundId(FundId)
    .NavTypeCode(NavTypeCode);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
