# com.finbourne.lusid.model.AdditionalRecipeReference
A further recipe to value the same request under. Its result is one block of additionalResults.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**recipeId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**label** | **String** | An optional name for the block, unique within the request ignoring case. Starts with a letter and holds  letters, digits, underscores or hyphens. When omitted the block is labelled &#39;scope/code&#39;. | [optional] [default to String]

```java
import com.finbourne.lusid.model.AdditionalRecipeReference;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId RecipeId = new ResourceId();
@jakarta.annotation.Nullable String Label = "example Label";


AdditionalRecipeReference additionalRecipeReferenceInstance = new AdditionalRecipeReference()
    .RecipeId(RecipeId)
    .Label(Label);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
