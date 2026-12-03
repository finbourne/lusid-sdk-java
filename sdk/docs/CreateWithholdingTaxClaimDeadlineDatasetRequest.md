# com.finbourne.lusid.model.CreateWithholdingTaxClaimDeadlineDatasetRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scope** | **String** | The scope of the claim deadline dataset to create. | [default to String]
**code** | **String** | The code of the claim deadline dataset to create. Together with the scope this uniquely identifies the relational dataset definition that backs it. | [default to String]

```java
import com.finbourne.lusid.model.CreateWithholdingTaxClaimDeadlineDatasetRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

String Scope = "example Scope";
String Code = "example Code";


CreateWithholdingTaxClaimDeadlineDatasetRequest createWithholdingTaxClaimDeadlineDatasetRequestInstance = new CreateWithholdingTaxClaimDeadlineDatasetRequest()
    .Scope(Scope)
    .Code(Code);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
