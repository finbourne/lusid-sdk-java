# com.finbourne.lusid.model.SetSequencePurposeRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**purpose** | **String** | What the values of the sequence are intended to be used for. Replaces any purpose the sequence already has. Leave out or set to null to clear the purpose. Available values: TransactionId, SettlementInstructionId, OrderId, BlockId, PlacementId, ExecutionId, AllocationId, PaymentInstructionId, PaymentRecordId. | [optional] [default to String]

```java
import com.finbourne.lusid.model.SetSequencePurposeRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String Purpose = "example Purpose";


SetSequencePurposeRequest setSequencePurposeRequestInstance = new SetSequencePurposeRequest()
    .Purpose(Purpose);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
