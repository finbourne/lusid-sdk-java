# com.finbourne.lusid.model.WithholdingTaxConfiguration

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | [**URI**](URI.md) | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. | [optional] [default to URI]
**id** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**anomalyDataset** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**mainDataset** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**sourcePriority** | **List&lt;String&gt;** | The rule sources in priority order, most preferred first. Optional: a single-source customer configures none and loads its rate rows without a ruleSource, in which case no source filter is applied and specificity alone decides. | [optional] [default to List<String>]
**valueSources** | [**List&lt;WithholdingTaxValueSource&gt;**](WithholdingTaxValueSource.md) | One declaration per customer-defined matching dimension across both datasets, naming where the engine reads that dimension&#39;s value from. A dataset column name cannot imply a storage location, so a declaration is required for every customer dimension: an unmapped dimension is never supplied by the matching request, so no row ever matches on it and the customer silently gets a broader rate than they configured. No declaration is required for taxCountry or profileType, which the engine fills from the waterfall, nor for ruleSource, which is compared against SourcePriority. | [optional] [default to List<WithholdingTaxValueSource>]
**version** | [**Version**](Version.md) |  | [optional] [default to Version]
**claimDeadlineDataset** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**defaultReviewTeam** | **String** | The team that owns a new withholding tax reclaim review. Optional. A team is a label of at most 64 characters. It starts with a letter or a digit, and after that it has only letters, digits, single spaces and the characters &amp; . _ - ( ). A letter or a digit can carry combining marks, such as an accent written as a separate mark. A name cannot end with a space, and characters above U+FFFF are not accepted. | [optional] [default to String]
**otherReviewTeams** | **List&lt;String&gt;** | The other teams that a withholding tax reclaim review can be assigned to. Optional, and at most 50. Each name keeps the rules of the default review team&#39;s name. They need a default review team, and no team may appear twice across the two, whatever the case of its letters or the form of its accents. | [optional] [default to List<String>]
**deMinimisCutOffDataset** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]

```java
import com.finbourne.lusid.model.WithholdingTaxConfiguration;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable URI Href = URI.create("http://example.com/Href");
ResourceId Id = new ResourceId();
ResourceId AnomalyDataset = new ResourceId();
ResourceId MainDataset = new ResourceId();
@jakarta.annotation.Nullable List<String> SourcePriority = new List<String>();
@jakarta.annotation.Nullable List<WithholdingTaxValueSource> ValueSources = new List<WithholdingTaxValueSource>();
Version Version = new Version();
ResourceId ClaimDeadlineDataset = new ResourceId();
@jakarta.annotation.Nullable String DefaultReviewTeam = "example DefaultReviewTeam";
@jakarta.annotation.Nullable List<String> OtherReviewTeams = new List<String>();
ResourceId DeMinimisCutOffDataset = new ResourceId();
@jakarta.annotation.Nullable List<Link> Links = new List<Link>();


WithholdingTaxConfiguration withholdingTaxConfigurationInstance = new WithholdingTaxConfiguration()
    .Href(Href)
    .Id(Id)
    .AnomalyDataset(AnomalyDataset)
    .MainDataset(MainDataset)
    .SourcePriority(SourcePriority)
    .ValueSources(ValueSources)
    .Version(Version)
    .ClaimDeadlineDataset(ClaimDeadlineDataset)
    .DefaultReviewTeam(DefaultReviewTeam)
    .OtherReviewTeams(OtherReviewTeams)
    .DeMinimisCutOffDataset(DeMinimisCutOffDataset)
    .Links(Links);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
