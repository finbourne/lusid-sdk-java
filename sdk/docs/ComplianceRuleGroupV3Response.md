# com.finbourne.lusid.model.ComplianceRuleGroupV3Response
A standalone V3 compliance rule group as returned by the API: its identity, name, description and version.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**name** | **String** |  | [optional] [default to String]
**description** | **String** |  | [optional] [default to String]
**version** | [**Version**](Version.md) |  | [optional] [default to Version]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]

```java
import com.finbourne.lusid.model.ComplianceRuleGroupV3Response;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId Id = new ResourceId();
@jakarta.annotation.Nullable String Name = "example Name";
@jakarta.annotation.Nullable String Description = "example Description";
Version Version = new Version();
@jakarta.annotation.Nullable List<Link> Links = new List<Link>();


ComplianceRuleGroupV3Response complianceRuleGroupV3ResponseInstance = new ComplianceRuleGroupV3Response()
    .Id(Id)
    .Name(Name)
    .Description(Description)
    .Version(Version)
    .Links(Links);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
