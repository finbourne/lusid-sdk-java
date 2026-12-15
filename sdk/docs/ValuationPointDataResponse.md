# com.finbourne.lusid.model.ValuationPointDataResponse
The Valuation Point Data Response for the Fund and specified date.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | [**URI**](URI.md) | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. | [optional] [default to URI]
**type** | **String** | The Type of the associated Diary Entry (&#39;PeriodBoundary&#39;,&#39;ValuationPoint&#39;,&#39;Other&#39; or &#39;Adhoc&#39; when a diary entry wasn&#39;t used). Available values: PeriodBoundary, ValuationPoint, Other, Adhoc. | [default to String]
**status** | **String** | The status of a Diary Entry of Type &#39;ValuationPoint&#39;. Defaults to &#39;Estimate&#39; when upserting a diary entry, moves to &#39;Candidate&#39; or &#39;Final&#39; when a ValuationPoint is accepted, and &#39;Final&#39; when it is finalised.  The status of a Diary Entry becomes &#39;Unofficial&#39; when a diary entry wasn&#39;t used. Available values: Undefined, Estimate, Final, Candidate, Rejected, Initialising, Unofficial. | [default to String]
**fundDetails** | [**FundDetails**](FundDetails.md) |  | [default to FundDetails]
**fundValuationPointData** | [**FundValuationPointData**](FundValuationPointData.md) |  | [default to FundValuationPointData]
**shareClassData** | [**List&lt;ShareClassData&gt;**](ShareClassData.md) | The data for all share classes in fund. Share classes are identified by their short codes. | [default to List<ShareClassData>]
**valuationPointCode** | **String** | The code of the valuation point. | [optional] [default to String]
**previousValuationPointCode** | **String** | The code of the previous valuation point. | [optional] [default to String]
**apportionmentResults** | [**List&lt;ApportionmentBreakdown&gt;**](ApportionmentBreakdown.md) | The apportionment results for the valuation point: one fund-level entry plus one entry per allocation group. Empty for a non-unitised fund, which has nothing to apportion. | [optional] [default to List<ApportionmentBreakdown>]
**bucketSetResults** | [**List&lt;BucketSetResult&gt;**](BucketSetResult.md) | The bucket set results for the valuation point: for each bucket set, the per-node (fund and share class) buckets and NAV. A non-unitised fund has a fund node only. | [optional] [default to List<BucketSetResult>]
**stagedModifications** | [**StagedModificationsInfo**](StagedModificationsInfo.md) |  | [optional] [default to StagedModificationsInfo]
**isBackfilled** | **Boolean** | Set to True if the Valuation Point has backfilled bucket set results, False otherwise. | [optional] [default to Boolean]
**applyClearDown** | **Boolean** | Set to True if the Valuation Point applies a clear down, False otherwise. The Valuation Point shows its bucket values before the clear down, and the next Valuation Point opens from the balances after it. | [optional] [default to Boolean]
**diagnostics** | [**List&lt;ValuationPointDiagnostic&gt;**](ValuationPointDiagnostic.md) | Findings made while striking the valuation point that did not stop it but should be looked at, such as a fund structure holder whose declared sharing percentage in a member has drifted from the share its contributions make of that member&#39;s capital, or fees that failed to strike. Absent when there are none. | [optional] [default to List<ValuationPointDiagnostic>]
**bucketSetSeeds** | [**List&lt;BucketSetSeed&gt;**](BucketSetSeed.md) | The bucket set seeds set on the Valuation Point, when the request resolved to the Valuation Point itself. Null when it has none. | [optional] [default to List<BucketSetSeed>]
**partnerInterestShares** | [**List&lt;PartnerInterestShare&gt;**](PartnerInterestShare.md) | How each partner interest (LP, GP or carry) this fund holds in a partnership-enabled fund structure member flowed when the valuation point was struck: from the member&#39;s booked partner allocation to the holder&#39;s line, from a dry run of it while the member has not booked, at a provisional share of committed capital while the member cannot be allocated, or at the sharing percentage the fund structure edge declares. Absent when the fund holds none. | [optional] [default to List<PartnerInterestShare>]
**applyDeemedDisposals** | [**List&lt;DeemedDisposalSelection&gt;**](DeemedDisposalSelection.md) | The deemed disposal definitions the Valuation Point applies, in the order they run, when the request resolved to the Valuation Point itself, each with its mode, &#39;Recalculate&#39; or &#39;Fixed&#39;. Empty when it applies none. | [optional] [default to List<DeemedDisposalSelection>]
**nextPeriodApportionment** | [**NextPeriodApportionment**](NextPeriodApportionment.md) |  | [optional] [default to NextPeriodApportionment]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]

```java
import com.finbourne.lusid.model.ValuationPointDataResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable URI Href = URI.create("http://example.com/Href");
String Type = "example Type";
String Status = "example Status";
FundDetails FundDetails = new FundDetails();
FundValuationPointData FundValuationPointData = new FundValuationPointData();
List<ShareClassData> ShareClassData = new List<ShareClassData>();
@jakarta.annotation.Nullable String ValuationPointCode = "example ValuationPointCode";
@jakarta.annotation.Nullable String PreviousValuationPointCode = "example PreviousValuationPointCode";
@jakarta.annotation.Nullable List<ApportionmentBreakdown> ApportionmentResults = new List<ApportionmentBreakdown>();
@jakarta.annotation.Nullable List<BucketSetResult> BucketSetResults = new List<BucketSetResult>();
StagedModificationsInfo StagedModifications = new StagedModificationsInfo();
Boolean IsBackfilled = true;
Boolean ApplyClearDown = true;
@jakarta.annotation.Nullable List<ValuationPointDiagnostic> Diagnostics = new List<ValuationPointDiagnostic>();
@jakarta.annotation.Nullable List<BucketSetSeed> BucketSetSeeds = new List<BucketSetSeed>();
@jakarta.annotation.Nullable List<PartnerInterestShare> PartnerInterestShares = new List<PartnerInterestShare>();
@jakarta.annotation.Nullable List<DeemedDisposalSelection> ApplyDeemedDisposals = new List<DeemedDisposalSelection>();
NextPeriodApportionment NextPeriodApportionment = new NextPeriodApportionment();
@jakarta.annotation.Nullable List<Link> Links = new List<Link>();


ValuationPointDataResponse valuationPointDataResponseInstance = new ValuationPointDataResponse()
    .Href(Href)
    .Type(Type)
    .Status(Status)
    .FundDetails(FundDetails)
    .FundValuationPointData(FundValuationPointData)
    .ShareClassData(ShareClassData)
    .ValuationPointCode(ValuationPointCode)
    .PreviousValuationPointCode(PreviousValuationPointCode)
    .ApportionmentResults(ApportionmentResults)
    .BucketSetResults(BucketSetResults)
    .StagedModifications(StagedModifications)
    .IsBackfilled(IsBackfilled)
    .ApplyClearDown(ApplyClearDown)
    .Diagnostics(Diagnostics)
    .BucketSetSeeds(BucketSetSeeds)
    .PartnerInterestShares(PartnerInterestShares)
    .ApplyDeemedDisposals(ApplyDeemedDisposals)
    .NextPeriodApportionment(NextPeriodApportionment)
    .Links(Links);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
