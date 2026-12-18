# com.finbourne.lusid.model.TaxClient
A client of the tax area: a life company, which is a Fund that holds member Funds in a fund structure and is  inside the UK chargeable gains regime.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**displayName** | **String** | The name of the client, which is that of the company&#39;s own Fund. | [default to String]
**memberFunds** | [**List&lt;ResourceId&gt;**](ResourceId.md) | The member Funds the company holds that the caller can read, ordered by scope and code. | [default to List<ResourceId>]

```java
import com.finbourne.lusid.model.TaxClient;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId Id = new ResourceId();
String DisplayName = "example DisplayName";
List<ResourceId> MemberFunds = new List<ResourceId>();


TaxClient taxClientInstance = new TaxClient()
    .Id(Id)
    .DisplayName(DisplayName)
    .MemberFunds(MemberFunds);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
