# com.finbourne.lusid.model.ValuationPointOverview

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | [**URI**](URI.md) | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. | [optional] [default to URI]
**diaryEntryCode** | **String** | The code for the Valuation Point. | [default to String]
**diaryEntryVariant** | **String** | The Variant for the Valuation Point. Together with the valuation point code marks the unique branch for the NavType. | [optional] [default to String]
**effectiveFrom** | [**OffsetDateTime**](OffsetDateTime.md) | The effective time of the last Valuation Point. | [default to OffsetDateTime]
**effectiveTo** | [**OffsetDateTime**](OffsetDateTime.md) | The effective time of the current Valuation Point. | [default to OffsetDateTime]
**queryAsAt** | [**OffsetDateTime**](OffsetDateTime.md) | The query time of the Valuation Point. Defaults to latest. | [optional] [default to OffsetDateTime]
**type** | **String** | The type of the diary entry. This is &#39;ValuationPoint&#39;. Available values: PeriodBoundary, ValuationPoint, Other. | [default to String]
**status** | **String** | The status of the Valuation Point. Available values: Undefined, Estimate, Final, Candidate, Unofficial, Rejected. | [default to String]
**gav** | **java.math.BigDecimal** | The Gross Asset Value of the Fund or Share Class at the Valuation Point. This is effectively a summation of all Trial balance entries linked to accounts of types &#39;Asset&#39; and &#39;Liabilities&#39;. | [default to java.math.BigDecimal]
**nav** | **java.math.BigDecimal** | The Net Asset Value of the Fund or Share Class at the Valuation Point. This represents the GAV with any fees applied in the period. | [default to java.math.BigDecimal]
**holdingsAsAtOverride** | [**OffsetDateTime**](OffsetDateTime.md) | The optional AsAt Override to use for building holdings in the Valuation Point. Defaults to QueryAsAt. | [optional] [default to OffsetDateTime]
**valuationsAsAtOverride** | [**OffsetDateTime**](OffsetDateTime.md) | The optional AsAt Override to use for performing valuations in the Valuation Point. Defaults to QueryAsAt. | [optional] [default to OffsetDateTime]
**properties** | [**Map&lt;String, Property&gt;**](Property.md) | The Fee properties. These will be from the &#39;Fee&#39; domain. | [optional] [default to Map<String, Property>]
**bucketSetSeeds** | [**List&lt;BucketSetSeed&gt;**](BucketSetSeed.md) | The bucket set seeds set on this variant of the Valuation Point. Null when it has none. | [optional] [default to List<BucketSetSeed>]
**applyDeemedDisposals** | [**List&lt;DeemedDisposalSelection&gt;**](DeemedDisposalSelection.md) | The deemed disposal definitions this variant of the Valuation Point applies, in the order they run, each with its mode, &#39;Recalculate&#39; or &#39;Fixed&#39;. Empty when it applies none. | [optional] [default to List<DeemedDisposalSelection>]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]

```java
import com.finbourne.lusid.model.ValuationPointOverview;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable URI Href = URI.create("http://example.com/Href");
String DiaryEntryCode = "example DiaryEntryCode";
@jakarta.annotation.Nullable String DiaryEntryVariant = "example DiaryEntryVariant";
OffsetDateTime EffectiveFrom = OffsetDateTime.now();
OffsetDateTime EffectiveTo = OffsetDateTime.now();
OffsetDateTime QueryAsAt = OffsetDateTime.now();
String Type = "example Type";
String Status = "example Status";
java.math.BigDecimal Gav = new java.math.BigDecimal("100.00");
java.math.BigDecimal Nav = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable OffsetDateTime HoldingsAsAtOverride = OffsetDateTime.now();
@jakarta.annotation.Nullable OffsetDateTime ValuationsAsAtOverride = OffsetDateTime.now();
@jakarta.annotation.Nullable Map<String, Property> Properties = new Map<String, Property>();
@jakarta.annotation.Nullable List<BucketSetSeed> BucketSetSeeds = new List<BucketSetSeed>();
@jakarta.annotation.Nullable List<DeemedDisposalSelection> ApplyDeemedDisposals = new List<DeemedDisposalSelection>();
@jakarta.annotation.Nullable List<Link> Links = new List<Link>();


ValuationPointOverview valuationPointOverviewInstance = new ValuationPointOverview()
    .Href(Href)
    .DiaryEntryCode(DiaryEntryCode)
    .DiaryEntryVariant(DiaryEntryVariant)
    .EffectiveFrom(EffectiveFrom)
    .EffectiveTo(EffectiveTo)
    .QueryAsAt(QueryAsAt)
    .Type(Type)
    .Status(Status)
    .Gav(Gav)
    .Nav(Nav)
    .HoldingsAsAtOverride(HoldingsAsAtOverride)
    .ValuationsAsAtOverride(ValuationsAsAtOverride)
    .Properties(Properties)
    .BucketSetSeeds(BucketSetSeeds)
    .ApplyDeemedDisposals(ApplyDeemedDisposals)
    .Links(Links);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
