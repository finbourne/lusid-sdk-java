# com.finbourne.lusid.model.TaxTakeOnCheckSummary
The number of take-on reconciliation checks by status.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total** | **Integer** | The number of checks. | [optional] [default to Integer]
**passed** | **Integer** | The number of checks whose two sides agree within tolerance. | [optional] [default to Integer]
**failed** | **Integer** | The number of checks whose two sides differ by more than the tolerance. | [optional] [default to Integer]
**notApplicable** | **Integer** | The number of checks that have nothing to compare, for example the indexation date of a record loaded without one. | [optional] [default to Integer]
**allPassing** | **Boolean** | True when there is at least one passing check and no failing check. | [optional] [default to Boolean]

```java
import com.finbourne.lusid.model.TaxTakeOnCheckSummary;
import java.util.*;
import java.lang.System;
import java.net.URI;

Integer Total = new Integer("100.00");
Integer Passed = new Integer("100.00");
Integer Failed = new Integer("100.00");
Integer NotApplicable = new Integer("100.00");
Boolean AllPassing = true;


TaxTakeOnCheckSummary taxTakeOnCheckSummaryInstance = new TaxTakeOnCheckSummary()
    .Total(Total)
    .Passed(Passed)
    .Failed(Failed)
    .NotApplicable(NotApplicable)
    .AllPassing(AllPassing);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
