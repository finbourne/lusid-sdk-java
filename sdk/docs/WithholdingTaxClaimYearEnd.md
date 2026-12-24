# com.finbourne.lusid.model.WithholdingTaxClaimYearEnd

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**effectiveAt** | [**OffsetDateTime**](OffsetDateTime.md) | The effective datetime at which the year-end ends. | [default to OffsetDateTime]
**asAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt datetime at which the year-end read its transactions. A booking that was entered after it is not in the amounts of the year-end, unless the fund added it to the year-end as a post-close activity. | [default to OffsetDateTime]
**claimAmount** | **java.math.BigDecimal** | The amount of tax to reclaim that the year-end reported for the dividends of the claim, in the claim currency. The amounts of the year-end are found by the dividends of the claim, so they do not depend on the claim id. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. | [optional] [default to java.math.BigDecimal]
**status** | **String** | The status of the claim at the year-end, from the amounts that the year-end reported. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. Available values: Open, PartiallyReceived, FullyReceived, WrittenOff. | [optional] [default to String]
**received** | **java.math.BigDecimal** | The amount received in cash on the claim at the year-end, in the claim currency. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. | [optional] [default to java.math.BigDecimal]
**writtenOff** | **java.math.BigDecimal** | The amount written off on the claim at the year-end, in the claim currency. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. | [optional] [default to java.math.BigDecimal]
**outstanding** | **java.math.BigDecimal** | The amount that the claim still owed at the year-end, in the claim currency. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. | [optional] [default to java.math.BigDecimal]
**held** | **java.math.BigDecimal** | The cash that the claim held beyond its amount at the year-end, in the claim currency, with the sign of the claim amount. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. | [optional] [default to java.math.BigDecimal]
**windfall** | **java.math.BigDecimal** | The held cash of the claim that confirmations had taken as windfall at the year-end, in the claim currency, with the sign of the claim amount. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. | [optional] [default to java.math.BigDecimal]
**correctedSince** | **Boolean** | Whether the claim was corrected since the year-end: true when the claim at the year-end datetime, read at the asAt of the list, differs from what the year-end reported in claim amount, received, written off, held or windfall. A dividend that the year-end reported in the claim and that is in no claim now also counts. A booking that is dated after the year-end is in neither, so it is not a correction. | [default to Boolean]

```java
import com.finbourne.lusid.model.WithholdingTaxClaimYearEnd;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime EffectiveAt = OffsetDateTime.now();
OffsetDateTime AsAt = OffsetDateTime.now();
@jakarta.annotation.Nullable java.math.BigDecimal ClaimAmount = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable String Status = "example Status";
@jakarta.annotation.Nullable java.math.BigDecimal Received = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal WrittenOff = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal Outstanding = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal Held = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal Windfall = new java.math.BigDecimal("100.00");
Boolean CorrectedSince = true;


WithholdingTaxClaimYearEnd withholdingTaxClaimYearEndInstance = new WithholdingTaxClaimYearEnd()
    .EffectiveAt(EffectiveAt)
    .AsAt(AsAt)
    .ClaimAmount(ClaimAmount)
    .Status(Status)
    .Received(Received)
    .WrittenOff(WrittenOff)
    .Outstanding(Outstanding)
    .Held(Held)
    .Windfall(Windfall)
    .CorrectedSince(CorrectedSince);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
