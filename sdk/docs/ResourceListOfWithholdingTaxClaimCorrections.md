# com.finbourne.lusid.model.ResourceListOfWithholdingTaxClaimCorrections

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**values** | [**List&lt;WithholdingTaxClaimCorrections&gt;**](WithholdingTaxClaimCorrections.md) |  | [default to List<WithholdingTaxClaimCorrections>]
**href** | [**URI**](URI.md) |  | [optional] [default to URI]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]
**nextPage** | **String** |  | [optional] [default to String]
**previousPage** | **String** |  | [optional] [default to String]

```java
import com.finbourne.lusid.model.ResourceListOfWithholdingTaxClaimCorrections;
import java.util.*;
import java.lang.System;
import java.net.URI;

List<WithholdingTaxClaimCorrections> Values = new List<WithholdingTaxClaimCorrections>();
@jakarta.annotation.Nullable URI Href = URI.create("http://example.com/Href");
@jakarta.annotation.Nullable List<Link> Links = new List<Link>();
@jakarta.annotation.Nullable String NextPage = "example NextPage";
@jakarta.annotation.Nullable String PreviousPage = "example PreviousPage";


ResourceListOfWithholdingTaxClaimCorrections resourceListOfWithholdingTaxClaimCorrectionsInstance = new ResourceListOfWithholdingTaxClaimCorrections()
    .Values(Values)
    .Href(Href)
    .Links(Links)
    .NextPage(NextPage)
    .PreviousPage(PreviousPage);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
