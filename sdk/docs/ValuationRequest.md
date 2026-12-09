# com.finbourne.lusid.model.ValuationRequest
Specification object for the parameters of a valuation

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**recipeId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**asAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt date to use | [optional] [default to OffsetDateTime]
**metrics** | [**List&lt;AggregateSpec&gt;**](AggregateSpec.md) | The set of specifications to calculate or retrieve during the valuation and present in the results. For example:  AggregateSpec(&#39;Valuation/PV&#39;,&#39;Sum&#39;) for returning the PV (present value) of holdings  AggregateSpec(&#39;Holding/default/Units&#39;,&#39;Sum&#39;) for returning the units of holidays  AggregateSpec(&#39;Instrument/default/LusidInstrumentId&#39;,&#39;Value&#39;) for returning the Lusid Instrument identifier | [default to List<AggregateSpec>]
**groupBy** | **List&lt;String&gt;** | The set of items by which to perform grouping. This primarily matters when one or more of the metric operators is a mapping  that reduces set size, e.g. sum or proportion. The group-by statement determines the set of keys by which to break the results out. | [optional] [default to List<String>]
**filters** | [**List&lt;PropertyFilter&gt;**](PropertyFilter.md) | A set of filters to use to reduce the data found in a request. Equivalent to the &#39;where ...&#39; part of a Sql select statement.  For example, filter a set of values within a given range or matching a particular value. | [optional] [default to List<PropertyFilter>]
**sort** | [**List&lt;OrderBySpec&gt;**](OrderBySpec.md) | A (possibly empty/null) set of specifications for how to order the results. | [optional] [default to List<OrderBySpec>]
**reportCurrency** | **String** | Three to five letter currency string indicating what currency to report in for ReportCurrency denominated queries.  If not present, then the currency of the relevant portfolio will be used in its place. | [optional] [default to String]
**equipWithSubtotals** | **Boolean** | Flag directing the Valuation call to populate the results with subtotals of aggregates. | [optional] [default to Boolean]
**returnResultAsExpandedTypes** | **Boolean** | Financially meaningful results can be presented as either simple flat types or more complex expanded types.  For example, the present value (PV) of a holding could be represented either as a simple decimal (with currency implied)  or as a decimal-currency pair. This flag allows either representation to be returned. In the PV example,  the returned value would be the decimal-currency pair if this flag is true, or the decimal only if this flag is false. | [optional] [default to Boolean]
**includeOrderFlow** | [**OrderFlowConfiguration**](OrderFlowConfiguration.md) |  | [optional] [default to OrderFlowConfiguration]
**portfolioEntityIds** | [**List&lt;PortfolioEntityId&gt;**](PortfolioEntityId.md) | The set of portfolio or portfolio group identifier(s) that is to be valued. | [default to List<PortfolioEntityId>]
**valuationSchedule** | [**ValuationSchedule**](ValuationSchedule.md) |  | [default to ValuationSchedule]
**marketDataOverrides** | [**MarketDataOverrides**](MarketDataOverrides.md) |  | [optional] [default to MarketDataOverrides]
**corporateActionSourceId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**scenario** | [**ScenarioReference**](ScenarioReference.md) |  | [optional] [default to ScenarioReference]
**notionalDealingCostTableId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**additionalRecipes** | [**List&lt;AdditionalRecipeReference&gt;**](AdditionalRecipeReference.md) | Further recipes to value the same request under, one after another, each returned as one block of additionalResults as if it were the recipe of a separate request. Early access: off unless enabled for the client.  Each must match the recipe on every setting that changes which rows exist, and groupBy, sort and filters may only use keys whose value is the same under every recipe.     | Shared by every block | Per recipe (taken from the block&#39;s own recipe) |  | --- | --- |  | portfolios and groups, effective dates, &#x60;asAt&#x60;, &#x60;reportCurrency&#x60;, metrics list, &#x60;groupBy&#x60;, &#x60;filters&#x60;, &#x60;sort&#x60;, &#x60;marketDataOverrides&#x60;, &#x60;corporateActionSourceId&#x60;, &#x60;includeOrderFlow&#x60;, &#x60;notionalDealingCostTableId&#x60;, entitlements | market data rules and scopes, quote intervals, FX source, model rules, pricing basis and named prices, rounding, partial-success tolerance, accrual definition |     Holding settings must be equal across recipes, and the call is refused when they differ. The request&#39;s &#x60;scenario&#x60; applies to each block relative to that block&#39;s own recipe. Metric aliases resolve once, against the scope of the request&#39;s recipe.     | Recipe-independent (identify a row) | Recipe-dependent |  | --- | --- |  | keys of the &#x60;Instrument&#x60;, &#x60;Portfolio&#x60; and &#x60;Transaction&#x60; families; &#x60;Holding/HoldingId&#x60;, &#x60;Holding/TaxLotId&#x60;, &#x60;Holding/Units&#x60;, &#x60;Holding/default/Units&#x60;, &#x60;Holding/default/SubHoldingKey&#x60;, &#x60;Holding/HoldingType&#x60;, &#x60;Holding/default/Type&#x60;, &#x60;Analytic/default/ValuationDate&#x60; | &#x60;Valuation/_*&#x60;, &#x60;Quotes/_*&#x60;, &#x60;Risk/_*&#x60;, &#x60;Aggregation/Errors&#x60;, &#x60;Analytic/_*&#x60; except &#x60;Analytic/default/ValuationDate&#x60;, and every other key (other &#x60;Holding/_*&#x60;, &#x60;Commitment/_*&#x60;, &#x60;LegalEntity/_*&#x60;, &#x60;Counterparty/_*&#x60;, &#x60;Lookthrough/_*&#x60;, &#x60;ProfitAndLoss/_*&#x60;, &#x60;Collateral/_*&#x60;) |     Join each block to the primary result by the groupBy key values, never by row position: blocks are not promised the same number of rows or the same order. | [optional] [default to List<AdditionalRecipeReference>]

```java
import com.finbourne.lusid.model.ValuationRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId RecipeId = new ResourceId();
@jakarta.annotation.Nullable OffsetDateTime AsAt = OffsetDateTime.now();
List<AggregateSpec> Metrics = new List<AggregateSpec>();
@jakarta.annotation.Nullable List<String> GroupBy = new List<String>();
@jakarta.annotation.Nullable List<PropertyFilter> Filters = new List<PropertyFilter>();
@jakarta.annotation.Nullable List<OrderBySpec> Sort = new List<OrderBySpec>();
@jakarta.annotation.Nullable String ReportCurrency = "example ReportCurrency";
Boolean EquipWithSubtotals = true;
Boolean ReturnResultAsExpandedTypes = true;
OrderFlowConfiguration IncludeOrderFlow = new OrderFlowConfiguration();
List<PortfolioEntityId> PortfolioEntityIds = new List<PortfolioEntityId>();
ValuationSchedule ValuationSchedule = new ValuationSchedule();
MarketDataOverrides MarketDataOverrides = new MarketDataOverrides();
ResourceId CorporateActionSourceId = new ResourceId();
ScenarioReference Scenario = new ScenarioReference();
ResourceId NotionalDealingCostTableId = new ResourceId();
@jakarta.annotation.Nullable List<AdditionalRecipeReference> AdditionalRecipes = new List<AdditionalRecipeReference>();


ValuationRequest valuationRequestInstance = new ValuationRequest()
    .RecipeId(RecipeId)
    .AsAt(AsAt)
    .Metrics(Metrics)
    .GroupBy(GroupBy)
    .Filters(Filters)
    .Sort(Sort)
    .ReportCurrency(ReportCurrency)
    .EquipWithSubtotals(EquipWithSubtotals)
    .ReturnResultAsExpandedTypes(ReturnResultAsExpandedTypes)
    .IncludeOrderFlow(IncludeOrderFlow)
    .PortfolioEntityIds(PortfolioEntityIds)
    .ValuationSchedule(ValuationSchedule)
    .MarketDataOverrides(MarketDataOverrides)
    .CorporateActionSourceId(CorporateActionSourceId)
    .Scenario(Scenario)
    .NotionalDealingCostTableId(NotionalDealingCostTableId)
    .AdditionalRecipes(AdditionalRecipes);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
