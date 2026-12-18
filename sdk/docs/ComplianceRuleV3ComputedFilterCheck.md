# com.finbourne.lusid.model.ComplianceRuleV3ComputedFilterCheck
The limits a computed filter's measure is checked against: an optional upper limit, an optional lower limit, and the  unit both are expressed in.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**unit** | **String** | Available values: Absolute, Percentage. | [default to String]
**upper** | [**ComplianceRuleV3CheckLimit**](ComplianceRuleV3CheckLimit.md) |  | [optional] [default to ComplianceRuleV3CheckLimit]
**lower** | [**ComplianceRuleV3CheckLimit**](ComplianceRuleV3CheckLimit.md) |  | [optional] [default to ComplianceRuleV3CheckLimit]

```java
import com.finbourne.lusid.model.ComplianceRuleV3ComputedFilterCheck;
import java.util.*;
import java.lang.System;
import java.net.URI;

String Unit = "example Unit";
ComplianceRuleV3CheckLimit Upper = new ComplianceRuleV3CheckLimit();
ComplianceRuleV3CheckLimit Lower = new ComplianceRuleV3CheckLimit();


ComplianceRuleV3ComputedFilterCheck complianceRuleV3ComputedFilterCheckInstance = new ComplianceRuleV3ComputedFilterCheck()
    .Unit(Unit)
    .Upper(Upper)
    .Lower(Lower);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
