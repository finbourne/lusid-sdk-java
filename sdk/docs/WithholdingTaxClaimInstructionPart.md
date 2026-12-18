# com.finbourne.lusid.model.WithholdingTaxClaimInstructionPart

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dividendTransactionId** | **String** | The id of the dividend transaction whose reclaim leg the part is. | [default to String]
**subHoldingKeys** | [**Map&lt;String, PerpetualProperty&gt;**](PerpetualProperty.md) | The sub-holding key values of the part. | [optional] [default to Map<String, PerpetualProperty>]
**appliedAmount** | **java.math.BigDecimal** | The amount of the instruction that LUSID applied to the part, in the claim currency. | [default to java.math.BigDecimal]
**heldAmount** | **java.math.BigDecimal** | The part of the applied amount that the part of the claim holds beyond its amount, in the claim currency. | [default to java.math.BigDecimal]

```java
import com.finbourne.lusid.model.WithholdingTaxClaimInstructionPart;
import java.util.*;
import java.lang.System;
import java.net.URI;

String DividendTransactionId = "example DividendTransactionId";
@jakarta.annotation.Nullable Map<String, PerpetualProperty> SubHoldingKeys = new Map<String, PerpetualProperty>();
java.math.BigDecimal AppliedAmount = new java.math.BigDecimal("100.00");
java.math.BigDecimal HeldAmount = new java.math.BigDecimal("100.00");


WithholdingTaxClaimInstructionPart withholdingTaxClaimInstructionPartInstance = new WithholdingTaxClaimInstructionPart()
    .DividendTransactionId(DividendTransactionId)
    .SubHoldingKeys(SubHoldingKeys)
    .AppliedAmount(AppliedAmount)
    .HeldAmount(HeldAmount);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
