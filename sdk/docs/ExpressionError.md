# com.finbourne.lusid.model.ExpressionError
A problem with an expression, with where in the expression it arose.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **String** | The name of the error, as a LUSID error response for the same failure would give it. | [optional] [default to String]
**code** | **Integer** | The LUSID error code, as a LUSID error response for the same failure would give it. | [optional] [default to Integer]
**title** | **String** | A short description of the problem. | [optional] [default to String]
**detail** | **String** | A full description of the problem. | [optional] [default to String]
**errorDetails** | [**List&lt;Map&lt;String, String&gt;&gt;**](Map.md) | Any additional information about the problem. A problem with a particular request field gives the field under &#39;field&#39; and the message under &#39;message&#39;. | [optional] [default to List<Map<String, String>>]
**start** | **Integer** | The zero-based offset, in UTF-16 code units, of the start of the part of the expression the problem arose in. Null when the problem has no location in the expression, for example when the whole expression resolves to the wrong value type. | [optional] [default to Integer]
**length** | **Integer** | The length, in UTF-16 code units, of the part of the expression the problem arose in. Zero where the expression ends before something it needs. Null exactly when start is null. | [optional] [default to Integer]

```java
import com.finbourne.lusid.model.ExpressionError;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String Name = "example Name";
Integer Code = new Integer("100.00");
@jakarta.annotation.Nullable String Title = "example Title";
@jakarta.annotation.Nullable String Detail = "example Detail";
@jakarta.annotation.Nullable List<Map<String, String>> ErrorDetails = new List<Map<String, String>>();
@jakarta.annotation.Nullable Integer Start = new Integer("100.00");
@jakarta.annotation.Nullable Integer Length = new Integer("100.00");


ExpressionError expressionErrorInstance = new ExpressionError()
    .Name(Name)
    .Code(Code)
    .Title(Title)
    .Detail(Detail)
    .ErrorDetails(ErrorDetails)
    .Start(Start)
    .Length(Length);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
