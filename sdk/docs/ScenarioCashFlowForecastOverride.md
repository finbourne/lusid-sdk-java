# com.finbourne.lusid.model.ScenarioCashFlowForecastOverride
A document a scenario's loaded cash flows are read from on the cash ladder, ahead of the recipe's. A short form of  a recipe's result data rule for UnitResult/Valuation/Cashflows: what it leaves out is taken from the recipe's rule.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**documentCode** | **String** | The code of the document to read loaded cash flows (UnitResult/Valuation/Cashflows) from. 1 to 64 letters, digits, hyphens or underscores. | [default to String]
**scope** | **String** | The scope of the document in the structured result store. When absent, the scope of the recipe&#39;s rule for UnitResult/Valuation/Cashflows. | [optional] [default to String]
**supplier** | **String** | The supplier of the document, such as Client. When absent, the supplier of the recipe&#39;s rule for UnitResult/Valuation/Cashflows. | [optional] [default to String]

```java
import com.finbourne.lusid.model.ScenarioCashFlowForecastOverride;
import java.util.*;
import java.lang.System;
import java.net.URI;

String DocumentCode = "example DocumentCode";
@jakarta.annotation.Nullable String Scope = "example Scope";
@jakarta.annotation.Nullable String Supplier = "example Supplier";


ScenarioCashFlowForecastOverride scenarioCashFlowForecastOverrideInstance = new ScenarioCashFlowForecastOverride()
    .DocumentCode(DocumentCode)
    .Scope(Scope)
    .Supplier(Supplier);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
