# com.finbourne.lusid.model.CreateWithholdingTaxDeMinimisCutOffDatasetRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scope** | **String** | The scope of the de minimis cut-off dataset to create. | [default to String]
**code** | **String** | The code of the de minimis cut-off dataset to create. Together with the scope this uniquely identifies the relational dataset definition that backs it. | [default to String]

```java
import com.finbourne.lusid.model.CreateWithholdingTaxDeMinimisCutOffDatasetRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

String Scope = "example Scope";
String Code = "example Code";


CreateWithholdingTaxDeMinimisCutOffDatasetRequest createWithholdingTaxDeMinimisCutOffDatasetRequestInstance = new CreateWithholdingTaxDeMinimisCutOffDatasetRequest()
    .Scope(Scope)
    .Code(Code);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
