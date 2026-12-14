# com.finbourne.lusid.model.DeemedDisposalSelection
A deemed disposal definition a Valuation Point applies, and how its deemed disposals are kept once the Valuation Point is final.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scope** | **String** | The scope of the deemed disposal definition. | [default to String]
**code** | **String** | The code of the deemed disposal definition. | [default to String]
**mode** | **String** | Defaults to &#39;Recalculate&#39;. How the deemed disposals of this definition are kept once the Valuation Point is final. &#39;Recalculate&#39; works them out again on every read, so a later correction reverses them and trues them up. &#39;Fixed&#39; keeps them as they were booked when the Valuation Point was made final. Available values: Recalculate, Fixed. | [optional] [default to String]

```java
import com.finbourne.lusid.model.DeemedDisposalSelection;
import java.util.*;
import java.lang.System;
import java.net.URI;

String Scope = "example Scope";
String Code = "example Code";
@jakarta.annotation.Nullable String Mode = "example Mode";


DeemedDisposalSelection deemedDisposalSelectionInstance = new DeemedDisposalSelection()
    .Scope(Scope)
    .Code(Code)
    .Mode(Mode);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
