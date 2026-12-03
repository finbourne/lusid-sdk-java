# com.finbourne.lusid.model.PagedResourceListOfComplianceRunV3PortfolioResultInfo

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**nextPage** | **String** |  | [optional] [default to String]
**previousPage** | **String** |  | [optional] [default to String]
**values** | [**List&lt;ComplianceRunV3PortfolioResultInfo&gt;**](ComplianceRunV3PortfolioResultInfo.md) |  | [default to List<ComplianceRunV3PortfolioResultInfo>]
**href** | [**URI**](URI.md) |  | [optional] [default to URI]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]

```java
import com.finbourne.lusid.model.PagedResourceListOfComplianceRunV3PortfolioResultInfo;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String NextPage = "example NextPage";
@jakarta.annotation.Nullable String PreviousPage = "example PreviousPage";
List<ComplianceRunV3PortfolioResultInfo> Values = new List<ComplianceRunV3PortfolioResultInfo>();
@jakarta.annotation.Nullable URI Href = URI.create("http://example.com/Href");
@jakarta.annotation.Nullable List<Link> Links = new List<Link>();


PagedResourceListOfComplianceRunV3PortfolioResultInfo pagedResourceListOfComplianceRunV3PortfolioResultInfoInstance = new PagedResourceListOfComplianceRunV3PortfolioResultInfo()
    .NextPage(NextPage)
    .PreviousPage(PreviousPage)
    .Values(Values)
    .Href(Href)
    .Links(Links);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
