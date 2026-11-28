# com.finbourne.lusid.model.ComplianceBreakdownGroupCounts
The number of a rule's breakdown groups measured on a portfolio, by status.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**passed** | **Integer** |  | [default to Integer]
**warning** | **Integer** |  | [default to Integer]
**failed** | **Integer** |  | [default to Integer]
**missingData** | **Integer** |  | [default to Integer]

```java
import com.finbourne.lusid.model.ComplianceBreakdownGroupCounts;
import java.util.*;
import java.lang.System;
import java.net.URI;

Integer Passed = new Integer("100.00");
Integer Warning = new Integer("100.00");
Integer Failed = new Integer("100.00");
Integer MissingData = new Integer("100.00");


ComplianceBreakdownGroupCounts complianceBreakdownGroupCountsInstance = new ComplianceBreakdownGroupCounts()
    .Passed(Passed)
    .Warning(Warning)
    .Failed(Failed)
    .MissingData(MissingData);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
