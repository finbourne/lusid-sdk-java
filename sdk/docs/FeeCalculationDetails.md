# com.finbourne.lusid.model.FeeCalculationDetails

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**holdings** | [**List&lt;FeeHoldingContribution&gt;**](FeeHoldingContribution.md) | The holdings the calculation base selected, with what each contributed to it. Empty when nothing matched. | [default to List<FeeHoldingContribution>]
**warnings** | **List&lt;String&gt;** | Warnings raised while resolving the calculation base, such as a filter that matched no holdings or an instrument with no notional exposure, each of which resolved to zero rather than failing. | [default to List<String>]

```java
import com.finbourne.lusid.model.FeeCalculationDetails;
import java.util.*;
import java.lang.System;
import java.net.URI;

List<FeeHoldingContribution> Holdings = new List<FeeHoldingContribution>();
List<String> Warnings = new List<String>();


FeeCalculationDetails feeCalculationDetailsInstance = new FeeCalculationDetails()
    .Holdings(Holdings)
    .Warnings(Warnings);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
