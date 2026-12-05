# com.finbourne.lusid.model.GetCustodianAccountsByPortfolioIdsResponse
The response from getting Custodian Accounts by portfolio id.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**values** | [**Map&lt;String, List&lt;CustodianAccount&gt;&gt;**](List.md) | The Custodian Accounts of each requested portfolio that has at least one, keyed by the portfolio&#39;s {scope}/{code}. | [optional] [default to Map<String, List<CustodianAccount>>]
**failed** | [**Map&lt;String, ErrorDetail&gt;**](ErrorDetail.md) | The requested portfolios for which no Custodian Accounts are returned, keyed by the portfolio&#39;s {scope}/{code}, along with the nature of the failure. | [optional] [default to Map<String, ErrorDetail>]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]

```java
import com.finbourne.lusid.model.GetCustodianAccountsByPortfolioIdsResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable Map<String, List<CustodianAccount>> Values = new Map<String, List<CustodianAccount>>();
@jakarta.annotation.Nullable Map<String, ErrorDetail> Failed = new Map<String, ErrorDetail>();
@jakarta.annotation.Nullable List<Link> Links = new List<Link>();


GetCustodianAccountsByPortfolioIdsResponse getCustodianAccountsByPortfolioIdsResponseInstance = new GetCustodianAccountsByPortfolioIdsResponse()
    .Values(Values)
    .Failed(Failed)
    .Links(Links);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
