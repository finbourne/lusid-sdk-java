# com.finbourne.lusid.model.WithholdingTaxClaimFutureBooking

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instructionId** | **String** | The id of the settlement instruction that is the booking. | [default to String]
**kind** | **String** | What the booking is: Receipt for cash, WriteOff for a write-off, or HeldConfirmation for a confirmation of held cash as windfall. Available values: Receipt, WriteOff, HeldConfirmation. | [default to String]
**amount** | **java.math.BigDecimal** | The booked amount in the claim currency, with the sign of the instruction. Null when a receipt in another currency states no amount in the claim currency. | [optional] [default to java.math.BigDecimal]
**date** | [**OffsetDateTime**](OffsetDateTime.md) | The actual settlement datetime of the booking. | [default to OffsetDateTime]

```java
import com.finbourne.lusid.model.WithholdingTaxClaimFutureBooking;
import java.util.*;
import java.lang.System;
import java.net.URI;

String InstructionId = "example InstructionId";
String Kind = "example Kind";
@jakarta.annotation.Nullable java.math.BigDecimal Amount = new java.math.BigDecimal("100.00");
OffsetDateTime Date = OffsetDateTime.now();


WithholdingTaxClaimFutureBooking withholdingTaxClaimFutureBookingInstance = new WithholdingTaxClaimFutureBooking()
    .InstructionId(InstructionId)
    .Kind(Kind)
    .Amount(Amount)
    .Date(Date);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
