# com.finbourne.lusid.model.NextPeriodApportionmentNode
The factors for the fund, or for one allocation group within it, under its apportionment method.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allocationGroupCode** | **String** | The allocation group the factors split within. Absent for the fund&#39;s own factors. | [optional] [default to String]
**apportionmentMethod** | **String** | The property key of the apportionment method the factors were calculated by. The fund&#39;s own factors are always prior NAV plus dealing. | [default to String]
**members** | [**List&lt;NextPeriodApportionmentMember&gt;**](NextPeriodApportionmentMember.md) | Each share class&#39;s factor, with the opening NAV and dealing it comes from where the method splits by them. | [default to List<NextPeriodApportionmentMember>]

```java
import com.finbourne.lusid.model.NextPeriodApportionmentNode;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String AllocationGroupCode = "example AllocationGroupCode";
String ApportionmentMethod = "example ApportionmentMethod";
List<NextPeriodApportionmentMember> Members = new List<NextPeriodApportionmentMember>();


NextPeriodApportionmentNode nextPeriodApportionmentNodeInstance = new NextPeriodApportionmentNode()
    .AllocationGroupCode(AllocationGroupCode)
    .ApportionmentMethod(ApportionmentMethod)
    .Members(Members);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
