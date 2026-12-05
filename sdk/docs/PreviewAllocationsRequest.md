# com.finbourne.lusid.model.PreviewAllocationsRequest
The request body for the PreviewAllocations endpoint.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**blockId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**quantity** | **java.math.BigDecimal** | The quantity that would be placed, which has to be greater than zero. It is allocated as though a placement  of this quantity had been executed in full. | [default to java.math.BigDecimal]
**portfolioWeights** | [**List&lt;PortfolioWeight&gt;**](PortfolioWeight.md) | The portfolio weights that decide the allocation split between Portfolios. Give them only for a Block that  has no Orders, and leave them out for a Block that has Orders, which is allocated to those Orders.  Weights are relative to each other and are not required to sum to 1 or 100. | [optional] [default to List<PortfolioWeight>]

```java
import com.finbourne.lusid.model.PreviewAllocationsRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId BlockId = new ResourceId();
java.math.BigDecimal Quantity = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable List<PortfolioWeight> PortfolioWeights = new List<PortfolioWeight>();


PreviewAllocationsRequest previewAllocationsRequestInstance = new PreviewAllocationsRequest()
    .BlockId(BlockId)
    .Quantity(Quantity)
    .PortfolioWeights(PortfolioWeights);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
