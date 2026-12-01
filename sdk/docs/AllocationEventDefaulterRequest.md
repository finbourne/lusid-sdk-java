# com.finbourne.lusid.model.AllocationEventDefaulterRequest
One line that defaulted on the call a Default names, as a request names it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**commitmentLineId** | **String** | The commitment line that defaulted. It must have been called on the defaulted call, have something outstanding on it, and not be defaulted on it already. | [default to String]
**amount** | **java.math.BigDecimal** | The amount the line defaulted on, in the call currency: above zero and at most what the line still owes on the call. Absent means its whole outstanding. | [optional] [default to java.math.BigDecimal]

```java
import com.finbourne.lusid.model.AllocationEventDefaulterRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

String CommitmentLineId = "example CommitmentLineId";
@jakarta.annotation.Nullable java.math.BigDecimal Amount = new java.math.BigDecimal("100.00");


AllocationEventDefaulterRequest allocationEventDefaulterRequestInstance = new AllocationEventDefaulterRequest()
    .CommitmentLineId(CommitmentLineId)
    .Amount(Amount);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
