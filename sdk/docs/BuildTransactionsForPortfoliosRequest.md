# com.finbourne.lusid.model.BuildTransactionsForPortfoliosRequest
The request used to build transactions across a set of transaction portfolios.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolioIds** | [**List&lt;PortfolioEntityId&gt;**](PortfolioEntityId.md) | The transaction portfolios to build transactions for. Each must be a single transaction portfolio, not a portfolio group. Repeated identifiers are built once. | [default to List<PortfolioEntityId>]
**queryParameters** | [**TransactionQueryParameters**](TransactionQueryParameters.md) |  | [default to TransactionQueryParameters]

```java
import com.finbourne.lusid.model.BuildTransactionsForPortfoliosRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

List<PortfolioEntityId> PortfolioIds = new List<PortfolioEntityId>();
TransactionQueryParameters QueryParameters = new TransactionQueryParameters();


BuildTransactionsForPortfoliosRequest buildTransactionsForPortfoliosRequestInstance = new BuildTransactionsForPortfoliosRequest()
    .PortfolioIds(PortfolioIds)
    .QueryParameters(QueryParameters);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
