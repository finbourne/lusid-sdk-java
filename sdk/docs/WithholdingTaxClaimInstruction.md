# com.finbourne.lusid.model.WithholdingTaxClaimInstruction

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instructionId** | **String** | The id of the settlement instruction. | [default to String]
**kind** | **String** | What the instruction is: Receipt for cash, WriteOff for a write-off, or HeldConfirmation for a confirmation of held cash as windfall. Available values: Receipt, WriteOff, HeldConfirmation. | [default to String]
**amount** | **java.math.BigDecimal** | The amount that the instruction states, in the claim currency. For a receipt in another currency that states no amount in the claim currency: the amount that LUSID applied to this claim, or null when LUSID did not apply it. | [optional] [default to java.math.BigDecimal]
**date** | [**OffsetDateTime**](OffsetDateTime.md) | The actual settlement datetime of the instruction. | [default to OffsetDateTime]
**status** | **String** | What LUSID did with the instruction: Applied, Rejected when LUSID refused it on the claim, Invalid when LUSID could not put it on the claim, or Inactive when it was cancelled. Available values: Applied, Rejected, Invalid, Inactive. | [default to String]
**problemCode** | **String** | Why LUSID did not apply the instruction. Null when the instruction is Applied or Inactive. | [optional] [default to String]
**reasonCode** | **String** | The reason code of a write-off or of a confirmation of held cash. Null for a receipt. | [optional] [default to String]
**paidCurrency** | **String** | The currency of the cash paid, for a receipt in another currency than the claim currency. Null otherwise. | [optional] [default to String]
**paidAmount** | **java.math.BigDecimal** | The cash paid, in the paid currency, for a receipt in another currency than the claim currency. Null otherwise. | [optional] [default to java.math.BigDecimal]
**custodianAccountId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**appliedAmount** | **java.math.BigDecimal** | The amount of the instruction that LUSID applied to the claim, in the claim currency, with the sign of the claim amount. A receipt applies in full: what the claim cannot take of it is held, and is also in the held amount. A write-off applies no more than the claim owed, and a confirmation of held cash no more than the claim held. An instruction that names more than one claim shows on each claim the amount that LUSID applied to that claim. Zero when the instruction is not Applied. Null when LUSID has no record of the amount, or shared a receipt between a claim owed to the portfolio and a claim that it owes. | [optional] [default to java.math.BigDecimal]
**heldAmount** | **java.math.BigDecimal** | The part of the applied amount that the claim holds beyond its amount, in the claim currency: the part of a receipt for more than the claim owed. The applied amount less the held amount is what a receipt settled of the claim. A confirmation of held cash takes cash that is already in the held amount of a receipt, and does not lower it. Zero when the claim holds none of it. Null when LUSID has no record of the amount, or shared a receipt between a claim owed to the portfolio and a claim that it owes. | [optional] [default to java.math.BigDecimal]
**parts** | [**List&lt;WithholdingTaxClaimInstructionPart&gt;**](WithholdingTaxClaimInstructionPart.md) | The applied and the held amount of the instruction on each part of the claim. A part on which the instruction has neither amount has no entry. Empty when the applied amount and the held amount are zero or null. | [default to List<WithholdingTaxClaimInstructionPart>]

```java
import com.finbourne.lusid.model.WithholdingTaxClaimInstruction;
import java.util.*;
import java.lang.System;
import java.net.URI;

String InstructionId = "example InstructionId";
String Kind = "example Kind";
@jakarta.annotation.Nullable java.math.BigDecimal Amount = new java.math.BigDecimal("100.00");
OffsetDateTime Date = OffsetDateTime.now();
String Status = "example Status";
@jakarta.annotation.Nullable String ProblemCode = "example ProblemCode";
@jakarta.annotation.Nullable String ReasonCode = "example ReasonCode";
@jakarta.annotation.Nullable String PaidCurrency = "example PaidCurrency";
@jakarta.annotation.Nullable java.math.BigDecimal PaidAmount = new java.math.BigDecimal("100.00");
ResourceId CustodianAccountId = new ResourceId();
@jakarta.annotation.Nullable java.math.BigDecimal AppliedAmount = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal HeldAmount = new java.math.BigDecimal("100.00");
List<WithholdingTaxClaimInstructionPart> Parts = new List<WithholdingTaxClaimInstructionPart>();


WithholdingTaxClaimInstruction withholdingTaxClaimInstructionInstance = new WithholdingTaxClaimInstruction()
    .InstructionId(InstructionId)
    .Kind(Kind)
    .Amount(Amount)
    .Date(Date)
    .Status(Status)
    .ProblemCode(ProblemCode)
    .ReasonCode(ReasonCode)
    .PaidCurrency(PaidCurrency)
    .PaidAmount(PaidAmount)
    .CustodianAccountId(CustodianAccountId)
    .AppliedAmount(AppliedAmount)
    .HeldAmount(HeldAmount)
    .Parts(Parts);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
