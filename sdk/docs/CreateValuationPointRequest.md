# com.finbourne.lusid.model.CreateValuationPointRequest
A definition for the period you wish to close.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**valuationPointCode** | **String** | Unique code for the Valuation Point. | [default to String]
**variant** | **String** | Optional variant code. Only required when it is necessary to choose between scenarios with multiple estimates. | [optional] [default to String]
**name** | **String** | Identifiable Name assigned to the Valuation Point. | [optional] [default to String]
**effectiveAt** | [**OffsetDateTime**](OffsetDateTime.md) | The effective time of the diary entry. | [default to OffsetDateTime]
**queryAsAt** | [**OffsetDateTime**](OffsetDateTime.md) | The query time of the diary entry. Defaults to latest. | [optional] [default to OffsetDateTime]
**properties** | [**Map&lt;String, Property&gt;**](Property.md) | A set of properties for the diary entry. | [optional] [default to Map<String, Property>]
**applyClearDown** | **Boolean** | Defaults to false. Set to true if you want that the closed period to have the clear down applied. | [optional] [default to Boolean]
**holdingsAsAtOverride** | [**OffsetDateTime**](OffsetDateTime.md) | The optional AsAt Override to use for building holdings in the Valuation Point. Defaults to QueryAsAt. | [optional] [default to OffsetDateTime]
**valuationsAsAtOverride** | [**OffsetDateTime**](OffsetDateTime.md) | The optional AsAt Override to use for performing valuations in the Valuation Point. Defaults to QueryAsAt. | [optional] [default to OffsetDateTime]
**updateInclusionDateNavAdjustments** | **Boolean** | Defaults to false. Set to true if you have the required licence and want the InclusionDate property values to be used to determine whether items should be automatically included in the post close activities. | [optional] [default to Boolean]
**bucketSetSeeds** | [**List&lt;BucketSetSeedRequest&gt;**](BucketSetSeedRequest.md) | Defaults to null. The closing balances to seed for bucket sets at this estimate valuation point, at most one per bucket set. While the valuation point is an estimate, each seeded bucket set&#39;s flow bucket values are its seed; finalising the valuation point stores them, and the next valuation point opens from them. A bucket set can only be seeded when the previous final valuation point has no values for it. The seed is trusted input: it is not reconciled to the share class NAVs. | [optional] [default to List<BucketSetSeedRequest>]
**applyDeemedDisposals** | [**List&lt;DeemedDisposalSelection&gt;**](DeemedDisposalSelection.md) | Defaults to none. The deemed disposal definitions, each given by scope and code, that this valuation point applies when it is struck, in the order they run. Each definition must exist and may be named once. Each may carry a mode, &#39;Recalculate&#39; or &#39;Fixed&#39;; one given without a mode is &#39;Recalculate&#39;. Each estimate variant carries its own selection. | [optional] [default to List<DeemedDisposalSelection>]

```java
import com.finbourne.lusid.model.CreateValuationPointRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

String ValuationPointCode = "example ValuationPointCode";
@jakarta.annotation.Nullable String Variant = "example Variant";
@jakarta.annotation.Nullable String Name = "example Name";
OffsetDateTime EffectiveAt = OffsetDateTime.now();
@jakarta.annotation.Nullable OffsetDateTime QueryAsAt = OffsetDateTime.now();
@jakarta.annotation.Nullable Map<String, Property> Properties = new Map<String, Property>();
Boolean ApplyClearDown = true;
@jakarta.annotation.Nullable OffsetDateTime HoldingsAsAtOverride = OffsetDateTime.now();
@jakarta.annotation.Nullable OffsetDateTime ValuationsAsAtOverride = OffsetDateTime.now();
Boolean UpdateInclusionDateNavAdjustments = true;
@jakarta.annotation.Nullable List<BucketSetSeedRequest> BucketSetSeeds = new List<BucketSetSeedRequest>();
@jakarta.annotation.Nullable List<DeemedDisposalSelection> ApplyDeemedDisposals = new List<DeemedDisposalSelection>();


CreateValuationPointRequest createValuationPointRequestInstance = new CreateValuationPointRequest()
    .ValuationPointCode(ValuationPointCode)
    .Variant(Variant)
    .Name(Name)
    .EffectiveAt(EffectiveAt)
    .QueryAsAt(QueryAsAt)
    .Properties(Properties)
    .ApplyClearDown(ApplyClearDown)
    .HoldingsAsAtOverride(HoldingsAsAtOverride)
    .ValuationsAsAtOverride(ValuationsAsAtOverride)
    .UpdateInclusionDateNavAdjustments(UpdateInclusionDateNavAdjustments)
    .BucketSetSeeds(BucketSetSeeds)
    .ApplyDeemedDisposals(ApplyDeemedDisposals);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
