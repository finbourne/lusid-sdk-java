# com.finbourne.lusid.model.UpsertComplianceRuleGroupV3Request
A request to create or update a standalone V3 compliance rule group.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**name** | **String** |  | [optional] [default to String]
**description** | **String** |  | [optional] [default to String]

```java
import com.finbourne.lusid.model.UpsertComplianceRuleGroupV3Request;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId Id = new ResourceId();
@jakarta.annotation.Nullable String Name = "example Name";
@jakarta.annotation.Nullable String Description = "example Description";


UpsertComplianceRuleGroupV3Request upsertComplianceRuleGroupV3RequestInstance = new UpsertComplianceRuleGroupV3Request()
    .Id(Id)
    .Name(Name)
    .Description(Description);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
