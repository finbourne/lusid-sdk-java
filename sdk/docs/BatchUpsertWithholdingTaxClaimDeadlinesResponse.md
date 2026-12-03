# com.finbourne.lusid.model.BatchUpsertWithholdingTaxClaimDeadlinesResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**values** | [**Map&lt;String, WithholdingTaxClaimDeadline&gt;**](WithholdingTaxClaimDeadline.md) | A list of data points that were successfully upserted. | [default to Map<String, WithholdingTaxClaimDeadline>]
**failed** | [**Map&lt;String, ErrorDetail&gt;**](ErrorDetail.md) | A list of data points that failed to be upserted, along with the associated error message. | [optional] [default to Map<String, ErrorDetail>]
**href** | [**URI**](URI.md) | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. | [optional] [default to URI]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]

```java
import com.finbourne.lusid.model.BatchUpsertWithholdingTaxClaimDeadlinesResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

Map<String, WithholdingTaxClaimDeadline> Values = new Map<String, WithholdingTaxClaimDeadline>();
@jakarta.annotation.Nullable Map<String, ErrorDetail> Failed = new Map<String, ErrorDetail>();
@jakarta.annotation.Nullable URI Href = URI.create("http://example.com/Href");
@jakarta.annotation.Nullable List<Link> Links = new List<Link>();


BatchUpsertWithholdingTaxClaimDeadlinesResponse batchUpsertWithholdingTaxClaimDeadlinesResponseInstance = new BatchUpsertWithholdingTaxClaimDeadlinesResponse()
    .Values(Values)
    .Failed(Failed)
    .Href(Href)
    .Links(Links);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
