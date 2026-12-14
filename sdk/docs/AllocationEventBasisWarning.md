# com.finbourne.lusid.model.AllocationEventBasisWarning
One thing the basis source had to work around when it read the register for an Allocation Event.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **String** | The warning, for example MissingFeeRate or RoundingPartnerNotParticipant. | [optional] [default to String]
**investorRecordId** | **String** | The investor record the warning concerns, or absent when it concerns the event as a whole. | [optional] [default to String]
**commitmentLineId** | **String** | The commitment (register) line the warning concerns, for example the line a DealPaidInLineWeighsNothing warning found with nothing paid into the deal. Absent when the warning concerns the investor record or the event as a whole. | [optional] [default to String]
**originMemberShortCode** | **String** | The deal the warning concerns, as the short code of the structure member it originates from, for example the deal a DealPaidInLineWeighsNothing warning&#39;s line has paid nothing into. Absent when the warning concerns no one deal. | [optional] [default to String]

```java
import com.finbourne.lusid.model.AllocationEventBasisWarning;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String Code = "example Code";
@jakarta.annotation.Nullable String InvestorRecordId = "example InvestorRecordId";
@jakarta.annotation.Nullable String CommitmentLineId = "example CommitmentLineId";
@jakarta.annotation.Nullable String OriginMemberShortCode = "example OriginMemberShortCode";


AllocationEventBasisWarning allocationEventBasisWarningInstance = new AllocationEventBasisWarning()
    .Code(Code)
    .InvestorRecordId(InvestorRecordId)
    .CommitmentLineId(CommitmentLineId)
    .OriginMemberShortCode(OriginMemberShortCode);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
