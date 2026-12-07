# com.finbourne.lusid.model.AdditionalRecipeFailure
Why an additional recipe failed while running, with the values the error response of a separate  valuation under that recipe carries.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **String** | The name of the failure, for example &#39;MarketResolverFailure&#39;. | [optional] [default to String]
**code** | **Integer** | The LUSID error code of the failure. | [optional] [default to Integer]
**httpStatus** | **Integer** | The HTTP status a separate valuation under this recipe returns for the failure. | [optional] [default to Integer]
**title** | **String** | A short description of the failure. | [optional] [default to String]
**detail** | **String** | A longer description of the failure. | [optional] [default to String]
**errorDetails** | [**List&lt;Map&lt;String, String&gt;&gt;**](Map.md) | The items of the failure, each with an &#39;id&#39; and a &#39;detail&#39;. | [optional] [default to List<Map<String, String>>]

```java
import com.finbourne.lusid.model.AdditionalRecipeFailure;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String Name = "example Name";
Integer Code = new Integer("100.00");
Integer HttpStatus = new Integer("100.00");
@jakarta.annotation.Nullable String Title = "example Title";
@jakarta.annotation.Nullable String Detail = "example Detail";
@jakarta.annotation.Nullable List<Map<String, String>> ErrorDetails = new List<Map<String, String>>();


AdditionalRecipeFailure additionalRecipeFailureInstance = new AdditionalRecipeFailure()
    .Name(Name)
    .Code(Code)
    .HttpStatus(HttpStatus)
    .Title(Title)
    .Detail(Detail)
    .ErrorDetails(ErrorDetails);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
