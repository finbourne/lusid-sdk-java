# com.finbourne.lusid.model.AllocationEventDealReset
What an Equalisation event moved of one commitment line's paid-in in one deal, or at fund level, so that after the close the line holds its paid-in share there.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**investorRecordId** | **String** | The investor record that holds the line. | [optional] [default to String]
**commitmentLineId** | **String** | The commitment line whose paid-in moved. | [optional] [default to String]
**originMemberShortCode** | **String** | The deal the paid-in moved in. Absent means fund level: paid-in that no call named a deal for. | [optional] [default to String]
**amount** | **java.math.BigDecimal** | What the line gained in the deal or at fund level, in the event currency; negative where it gave up. | [optional] [default to java.math.BigDecimal]
**unroundedShare** | **java.math.BigDecimal** | What the line holds in the deal or at fund level after the close, before rounding to the currency&#39;s minor unit. Later events that weight on paid-in for a deal use this figure. | [optional] [default to java.math.BigDecimal]

```java
import com.finbourne.lusid.model.AllocationEventDealReset;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String InvestorRecordId = "example InvestorRecordId";
@jakarta.annotation.Nullable String CommitmentLineId = "example CommitmentLineId";
@jakarta.annotation.Nullable String OriginMemberShortCode = "example OriginMemberShortCode";
java.math.BigDecimal Amount = new java.math.BigDecimal("100.00");
java.math.BigDecimal UnroundedShare = new java.math.BigDecimal("100.00");


AllocationEventDealReset allocationEventDealResetInstance = new AllocationEventDealReset()
    .InvestorRecordId(InvestorRecordId)
    .CommitmentLineId(CommitmentLineId)
    .OriginMemberShortCode(OriginMemberShortCode)
    .Amount(Amount)
    .UnroundedShare(UnroundedShare);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
