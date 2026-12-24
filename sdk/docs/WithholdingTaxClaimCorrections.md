# com.finbourne.lusid.model.WithholdingTaxClaimCorrections

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**claimId** | **String** | The id of the claim: the id of the instrument event that booked its dividends, or the id of the dividend transaction when the dividend is not from an event. The claims of one event that differ in custodian account, currency, pay date or direction have the same id. | [default to String]
**lusidInstrumentId** | **String** | The LUSID instrument id of the instrument that paid the dividend. | [default to String]
**custodianAccountId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**currency** | **String** | The currency of the claim. | [default to String]
**payDate** | [**OffsetDateTime**](OffsetDateTime.md) | The datetime at which the claim falls due: the contractual settlement date of its reclaim legs. | [default to OffsetDateTime]
**claimAmount** | **java.math.BigDecimal** | The amount of tax to reclaim, in the claim currency: the total of the parts. | [default to java.math.BigDecimal]
**corrections** | [**List&lt;WithholdingTaxClaimInstructionCorrection&gt;**](WithholdingTaxClaimInstructionCorrection.md) | The changes that later writes made to the receipts, write-offs and confirmations of held cash of the claim, in the order they were entered. One write can give more than one correction. A deleted instruction stays here, with the type Deleted. When the request sets includeYearEnd, a booking that is late for the last year-end of the portfolio&#39;s fund is here too, with the type BookedAfterYearEnd. Empty when the claim has none. | [default to List<WithholdingTaxClaimInstructionCorrection>]

```java
import com.finbourne.lusid.model.WithholdingTaxClaimCorrections;
import java.util.*;
import java.lang.System;
import java.net.URI;

String ClaimId = "example ClaimId";
String LusidInstrumentId = "example LusidInstrumentId";
ResourceId CustodianAccountId = new ResourceId();
String Currency = "example Currency";
OffsetDateTime PayDate = OffsetDateTime.now();
java.math.BigDecimal ClaimAmount = new java.math.BigDecimal("100.00");
List<WithholdingTaxClaimInstructionCorrection> Corrections = new List<WithholdingTaxClaimInstructionCorrection>();


WithholdingTaxClaimCorrections withholdingTaxClaimCorrectionsInstance = new WithholdingTaxClaimCorrections()
    .ClaimId(ClaimId)
    .LusidInstrumentId(LusidInstrumentId)
    .CustodianAccountId(CustodianAccountId)
    .Currency(Currency)
    .PayDate(PayDate)
    .ClaimAmount(ClaimAmount)
    .Corrections(Corrections);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
