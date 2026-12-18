# com.finbourne.lusid.model.FundConfiguration

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | [**URI**](URI.md) | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. | [optional] [default to URI]
**id** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**displayName** | **String** | The name of the FundConfiguration. | [optional] [default to String]
**description** | **String** | A description for the FundConfiguration. | [optional] [default to String]
**dealingFilters** | [**List&lt;ComponentFilter&gt;**](ComponentFilter.md) | The set of filters used to decide which JE lines are included in the dealing. | [optional] [default to List<ComponentFilter>]
**pnlFilters** | [**List&lt;ComponentFilter&gt;**](ComponentFilter.md) | The set of filters used to decide which JE lines are included in the PnL. | [optional] [default to List<ComponentFilter>]
**backOutFilters** | [**List&lt;ComponentFilter&gt;**](ComponentFilter.md) | The set of filters used to decide which JE lines are included in the back outs. | [optional] [default to List<ComponentFilter>]
**externalFeeFilters** | [**List&lt;ExternalFeeComponentFilter&gt;**](ExternalFeeComponentFilter.md) | The set of filters used to decide which JE lines are used for inputting fees from an external source. | [optional] [default to List<ExternalFeeComponentFilter>]
**properties** | [**Map&lt;String, Property&gt;**](Property.md) | A set of properties for the Fund Configuration. | [optional] [default to Map<String, Property>]
**version** | [**Version**](Version.md) |  | [optional] [default to Version]
**bucketSets** | [**List&lt;BucketSetDefinition&gt;**](BucketSetDefinition.md) | The ordered set of component bucket set definitions for this fund configuration. Each bucket set defines how JE lines are grouped into buckets at VP finalisation. A change is refused while a Fee of a Fund that uses this fund configuration reads a bucket the change would remove, or would have it read from another bucket set. | [optional] [default to List<BucketSetDefinition>]
**apportionmentBucketSet** | **String** | The code of the bucket set definition within this fund configuration that is designated as the apportionment bucket set. Must reference a BucketSetDefinition code within the BucketSets collection. Required when the fund configuration has bucket sets. | [optional] [default to String]
**apportionmentMethodProperty** | [**ApportionmentMethodProperty**](ApportionmentMethodProperty.md) |  | [optional] [default to ApportionmentMethodProperty]
**partnershipAccounting** | [**PartnershipAccountingConfiguration**](PartnershipAccountingConfiguration.md) |  | [optional] [default to PartnershipAccountingConfiguration]
**fundTerms** | [**FundTerms**](FundTerms.md) |  | [optional] [default to FundTerms]
**closings** | [**List&lt;FundClosing&gt;**](FundClosing.md) | The register of fund closings (first close, subsequent closes, final close) for partnership funds using this configuration. | [optional] [default to List<FundClosing>]
**splitMappings** | [**List&lt;SplitMapping&gt;**](SplitMapping.md) | How transactions are split into price components, by transaction class. Each mapping names the transaction classes it applies to, the bucket set whose per-unit values give the rates, and the buckets to split out. A transaction whose type requests a split but whose class has no mapping is not split. | [optional] [default to List<SplitMapping>]
**bucketSetMappings** | **Map&lt;String, String&gt;** | Maps a usage that LUSID knows, for example UKCorporationTax, to the code of the bucket set on this FundConfiguration that serves it. | [optional] [default to Map<String, String>]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]

```java
import com.finbourne.lusid.model.FundConfiguration;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable URI Href = URI.create("http://example.com/Href");
ResourceId Id = new ResourceId();
@jakarta.annotation.Nullable String DisplayName = "example DisplayName";
@jakarta.annotation.Nullable String Description = "example Description";
@jakarta.annotation.Nullable List<ComponentFilter> DealingFilters = new List<ComponentFilter>();
@jakarta.annotation.Nullable List<ComponentFilter> PnlFilters = new List<ComponentFilter>();
@jakarta.annotation.Nullable List<ComponentFilter> BackOutFilters = new List<ComponentFilter>();
@jakarta.annotation.Nullable List<ExternalFeeComponentFilter> ExternalFeeFilters = new List<ExternalFeeComponentFilter>();
@jakarta.annotation.Nullable Map<String, Property> Properties = new Map<String, Property>();
Version Version = new Version();
@jakarta.annotation.Nullable List<BucketSetDefinition> BucketSets = new List<BucketSetDefinition>();
@jakarta.annotation.Nullable String ApportionmentBucketSet = "example ApportionmentBucketSet";
ApportionmentMethodProperty ApportionmentMethodProperty = new ApportionmentMethodProperty();
PartnershipAccountingConfiguration PartnershipAccounting = new PartnershipAccountingConfiguration();
FundTerms FundTerms = new FundTerms();
@jakarta.annotation.Nullable List<FundClosing> Closings = new List<FundClosing>();
@jakarta.annotation.Nullable List<SplitMapping> SplitMappings = new List<SplitMapping>();
@jakarta.annotation.Nullable Map<String, String> BucketSetMappings = new Map<String, String>();
@jakarta.annotation.Nullable List<Link> Links = new List<Link>();


FundConfiguration fundConfigurationInstance = new FundConfiguration()
    .Href(Href)
    .Id(Id)
    .DisplayName(DisplayName)
    .Description(Description)
    .DealingFilters(DealingFilters)
    .PnlFilters(PnlFilters)
    .BackOutFilters(BackOutFilters)
    .ExternalFeeFilters(ExternalFeeFilters)
    .Properties(Properties)
    .Version(Version)
    .BucketSets(BucketSets)
    .ApportionmentBucketSet(ApportionmentBucketSet)
    .ApportionmentMethodProperty(ApportionmentMethodProperty)
    .PartnershipAccounting(PartnershipAccounting)
    .FundTerms(FundTerms)
    .Closings(Closings)
    .SplitMappings(SplitMappings)
    .BucketSetMappings(BucketSetMappings)
    .Links(Links);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
