# com.finbourne.lusid.model.AdditionalRecipeResultOfListAggregationBlock
The outcome of valuing the request under one additional recipe. Blocks are alternatives: join them to the  primary result by the groupBy key values, never by row position, and never add a metric across blocks.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**label** | **String** | The label of the requested element, or &#39;scope/code&#39; of its recipe when none was given. | [optional] [default to String]
**recipeId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**status** | **String** | &#39;Succeeded&#39; when the block holds a result, &#39;Failed&#39; when the recipe failed while running. Available values: Succeeded, Failed. | [default to String]
**result** | [**ListAggregationBlock**](ListAggregationBlock.md) |  | [optional] [default to ListAggregationBlock]
**failure** | [**AdditionalRecipeFailure**](AdditionalRecipeFailure.md) |  | [optional] [default to AdditionalRecipeFailure]

```java
import com.finbourne.lusid.model.AdditionalRecipeResultOfListAggregationBlock;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String Label = "example Label";
ResourceId RecipeId = new ResourceId();
String Status = "example Status";
ListAggregationBlock Result = new ListAggregationBlock();
AdditionalRecipeFailure Failure = new AdditionalRecipeFailure();


AdditionalRecipeResultOfListAggregationBlock additionalRecipeResultOfListAggregationBlockInstance = new AdditionalRecipeResultOfListAggregationBlock()
    .Label(Label)
    .RecipeId(RecipeId)
    .Status(Status)
    .Result(Result)
    .Failure(Failure);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
