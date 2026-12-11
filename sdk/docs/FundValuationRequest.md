# com.finbourne.lusid.model.FundValuationRequest
Specification object for the parameters of a valuation

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**asAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt date to use. | [optional] [default to OffsetDateTime]
**metrics** | [**List&lt;AggregateSpec&gt;**](AggregateSpec.md) | The set of specifications to calculate or retrieve during the valuation and present in the results. For example:  AggregateSpec(&#39;Valuation/PV&#39;,&#39;Sum&#39;) for returning the PV (present value) of holdings  AggregateSpec(&#39;Holding/default/Units&#39;,&#39;Sum&#39;) for returning the units of holidays  AggregateSpec(&#39;Instrument/default/LusidInstrumentId&#39;,&#39;Value&#39;) for returning the Lusid Instrument identifier | [default to List<AggregateSpec>]
**groupBy** | **List&lt;String&gt;** | The set of items by which to perform grouping. This primarily matters when one or more of the metric operators is a mapping  that reduces set size, e.g. sum or proportion. The group-by statement determines the set of keys by which to break the results out. | [optional] [default to List<String>]
**filters** | [**List&lt;PropertyFilter&gt;**](PropertyFilter.md) | A set of filters to use to reduce the data found in a request. Equivalent to the &#39;where ...&#39; part of a Sql select statement.  For example, filter a set of values within a given range or matching a particular value. | [optional] [default to List<PropertyFilter>]
**sort** | [**List&lt;OrderBySpec&gt;**](OrderBySpec.md) | A (possibly empty/null) set of specifications for how to order the results. | [optional] [default to List<OrderBySpec>]
**equipWithSubtotals** | **Boolean** | Flag directing the Valuation call to populate the results with subtotals of aggregates. | [optional] [default to Boolean]
**returnResultAsExpandedTypes** | **Boolean** | Financially meaningful results can be presented as either simple flat types or more complex expanded types.  For example, the present value (PV) of a holding could be represented either as a simple decimal (with currency implied)  or as a decimal-currency pair. This flag allows either representation to be returned. In the PV example,  the returned value would be the decimal-currency pair if this flag is true, or the decimal only if this flag is false. | [optional] [default to Boolean]
**includeOrderFlow** | [**OrderFlowConfiguration**](OrderFlowConfiguration.md) |  | [optional] [default to OrderFlowConfiguration]
**fundValuationSchedule** | [**FundValuationSchedule**](FundValuationSchedule.md) |  | [default to FundValuationSchedule]
**marketDataOverrides** | [**MarketDataOverrides**](MarketDataOverrides.md) |  | [optional] [default to MarketDataOverrides]
**corporateActionSourceId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**recipeId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**additionalRecipes** | [**List&lt;AdditionalRecipeReference&gt;**](AdditionalRecipeReference.md) | Further recipes to value the same request under, each returned as one block of additionalResults as if it were the NAV type&#39;s recipe. Early access: off unless enabled for the client.  Each block keeps the NAV type&#39;s portfolios, timeline, closed period, pricing basis and notional dealing cost table. Not supported in audit mode. | [optional] [default to List<AdditionalRecipeReference>]
**useNavTypeAdditionalRecipes** | **Boolean** | Also value under the additional recipes stored on the NAV type. A NAV type cannot store them yet, so this has no effect today. | [optional] [default to Boolean]

```java
import com.finbourne.lusid.model.FundValuationRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable OffsetDateTime AsAt = OffsetDateTime.now();
List<AggregateSpec> Metrics = new List<AggregateSpec>();
@jakarta.annotation.Nullable List<String> GroupBy = new List<String>();
@jakarta.annotation.Nullable List<PropertyFilter> Filters = new List<PropertyFilter>();
@jakarta.annotation.Nullable List<OrderBySpec> Sort = new List<OrderBySpec>();
Boolean EquipWithSubtotals = true;
Boolean ReturnResultAsExpandedTypes = true;
OrderFlowConfiguration IncludeOrderFlow = new OrderFlowConfiguration();
FundValuationSchedule FundValuationSchedule = new FundValuationSchedule();
MarketDataOverrides MarketDataOverrides = new MarketDataOverrides();
ResourceId CorporateActionSourceId = new ResourceId();
ResourceId RecipeId = new ResourceId();
@jakarta.annotation.Nullable List<AdditionalRecipeReference> AdditionalRecipes = new List<AdditionalRecipeReference>();
Boolean UseNavTypeAdditionalRecipes = true;


FundValuationRequest fundValuationRequestInstance = new FundValuationRequest()
    .AsAt(AsAt)
    .Metrics(Metrics)
    .GroupBy(GroupBy)
    .Filters(Filters)
    .Sort(Sort)
    .EquipWithSubtotals(EquipWithSubtotals)
    .ReturnResultAsExpandedTypes(ReturnResultAsExpandedTypes)
    .IncludeOrderFlow(IncludeOrderFlow)
    .FundValuationSchedule(FundValuationSchedule)
    .MarketDataOverrides(MarketDataOverrides)
    .CorporateActionSourceId(CorporateActionSourceId)
    .RecipeId(RecipeId)
    .AdditionalRecipes(AdditionalRecipes)
    .UseNavTypeAdditionalRecipes(UseNavTypeAdditionalRecipes);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
