# com.finbourne.lusid.model.AllocationEventDefaulter
One line that defaulted on the call a Default names: what the request asked for and what moved to the defaulted state.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**commitmentLineId** | **String** | The commitment line that defaulted. It must have been called on the defaulted call, have something outstanding on it, and not be defaulted on it already. | [optional] [default to String]
**amount** | **java.math.BigDecimal** | The amount the line defaulted on, in the call currency: above zero and at most what the line still owes on the call. Absent means its whole outstanding. | [optional] [default to java.math.BigDecimal]
**investorRecordId** | **String** | The investor record that holds the line, as the call shared it. | [optional] [default to String]
**defaultedAmount** | **java.math.BigDecimal** | What moved to the defaulted state on the call&#39;s receivables: still owed by the investor, but no longer counted as capital the fund expects. | [optional] [default to java.math.BigDecimal]

```java
import com.finbourne.lusid.model.AllocationEventDefaulter;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String CommitmentLineId = "example CommitmentLineId";
@jakarta.annotation.Nullable java.math.BigDecimal Amount = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable String InvestorRecordId = "example InvestorRecordId";
@jakarta.annotation.Nullable java.math.BigDecimal DefaultedAmount = new java.math.BigDecimal("100.00");


AllocationEventDefaulter allocationEventDefaulterInstance = new AllocationEventDefaulter()
    .CommitmentLineId(CommitmentLineId)
    .Amount(Amount)
    .InvestorRecordId(InvestorRecordId)
    .DefaultedAmount(DefaultedAmount);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
