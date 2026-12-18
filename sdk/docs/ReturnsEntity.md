# com.finbourne.lusid.model.ReturnsEntity
Returns entity, used for configuring the calculation of aggregated returns.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**recipeId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**recipeEntity** | **String** | Entity a recipe is retrieved from for use in the aggregated returns calculation. Either RecipeId or RecipeEntity must be specified. Available values: Portfolio, PortfolioGroup, ABOR. | [optional] [default to String]
**feeHandling** | **String** | Configures how fees are handled in the aggregated returns calculation. Available values: Net, Gross. | [optional] [default to String]
**flowHandling** | **String** | How a day&#39;s flows count in the base its calculated return is measured against. EndOfDay, which is the default when unset: the base is the net opening market value, so a flow booked during the day is not in it. BeginningOfDay: the base is the net opening market value plus the day&#39;s net flow. Available values: BeginningOfDay, EndOfDay. | [optional] [default to String]
**businessCalendar** | **String** | The calendar that picks the business days Volatility is measured over, named by its code among the standard holiday calendars or as scope/code. The return of a day that is not a business day is linked into the next business day. When unset, the business days are Monday to Friday. It is also the calendar FX rates and prices are read with, which matters where a recipe rule looks back in business days. For those reads it must be in the recipe&#39;s calendar scope, which is the standard holiday calendars when the recipe names none. There is a row for every calendar day whatever the calendar. A portfolio group uses the calendar of its own Returns entity, the one the request names. | [optional] [default to String]
**handleFlowDiscrepancy** | **String** | Configures handling for the case where net flows do not match the sum of tagged flows. Available values: TreatAsFlow, TreatAsGainloss, Error. | [optional] [default to String]

```java
import com.finbourne.lusid.model.ReturnsEntity;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId Id = new ResourceId();
ResourceId RecipeId = new ResourceId();
@jakarta.annotation.Nullable String RecipeEntity = "example RecipeEntity";
@jakarta.annotation.Nullable String FeeHandling = "example FeeHandling";
@jakarta.annotation.Nullable String FlowHandling = "example FlowHandling";
@jakarta.annotation.Nullable String BusinessCalendar = "example BusinessCalendar";
@jakarta.annotation.Nullable String HandleFlowDiscrepancy = "example HandleFlowDiscrepancy";


ReturnsEntity returnsEntityInstance = new ReturnsEntity()
    .Id(Id)
    .RecipeId(RecipeId)
    .RecipeEntity(RecipeEntity)
    .FeeHandling(FeeHandling)
    .FlowHandling(FlowHandling)
    .BusinessCalendar(BusinessCalendar)
    .HandleFlowDiscrepancy(HandleFlowDiscrepancy);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
