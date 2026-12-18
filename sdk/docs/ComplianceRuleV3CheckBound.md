# com.finbourne.lusid.model.ComplianceRuleV3CheckBound
A single bound of a check: at most one failure limit (hard or soft) and at most one warning limit (hard or soft),  and at least one limit. Breaching a failure limit fails the group and breaching only a warning limit warns it.  Hard and soft do not change the outcome: they tag the breach.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hardFailure** | [**ComplianceRuleV3CheckLimit**](ComplianceRuleV3CheckLimit.md) |  | [optional] [default to ComplianceRuleV3CheckLimit]
**softFailure** | [**ComplianceRuleV3CheckLimit**](ComplianceRuleV3CheckLimit.md) |  | [optional] [default to ComplianceRuleV3CheckLimit]
**hardWarning** | [**ComplianceRuleV3CheckLimit**](ComplianceRuleV3CheckLimit.md) |  | [optional] [default to ComplianceRuleV3CheckLimit]
**softWarning** | [**ComplianceRuleV3CheckLimit**](ComplianceRuleV3CheckLimit.md) |  | [optional] [default to ComplianceRuleV3CheckLimit]

```java
import com.finbourne.lusid.model.ComplianceRuleV3CheckBound;
import java.util.*;
import java.lang.System;
import java.net.URI;

ComplianceRuleV3CheckLimit HardFailure = new ComplianceRuleV3CheckLimit();
ComplianceRuleV3CheckLimit SoftFailure = new ComplianceRuleV3CheckLimit();
ComplianceRuleV3CheckLimit HardWarning = new ComplianceRuleV3CheckLimit();
ComplianceRuleV3CheckLimit SoftWarning = new ComplianceRuleV3CheckLimit();


ComplianceRuleV3CheckBound complianceRuleV3CheckBoundInstance = new ComplianceRuleV3CheckBound()
    .HardFailure(HardFailure)
    .SoftFailure(SoftFailure)
    .HardWarning(HardWarning)
    .SoftWarning(SoftWarning);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
