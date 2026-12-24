# com.finbourne.lusid.model.TaxpayerScope
One taxpayer, and the options of the loss deferral rule that apply to it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | [**URI**](URI.md) | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. | [optional] [default to URI]
**id** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**displayName** | **String** | The name of the taxpayer. Filterable. | [default to String]
**description** | **String** | A description of the taxpayer. Optional. Filterable. | [optional] [default to String]
**windowDaysBefore** | **Integer** | The number of days before a loss sale in which an acquisition is a replacement, from 0 to 365. Defaults to 30 if not specified. | [default to Integer]
**windowDaysAfter** | **Integer** | The number of days after a loss sale in which an acquisition is a replacement, from 0 to 365. Defaults to 30 if not specified. | [default to Integer]
**inScopeInstrumentTypes** | **List&lt;String&gt;** | The instrument types the loss deferral rule is applied to, for example &#39;Equity&#39;. Letters and digits only, at most 100 entries. An empty list leaves the choice to the defaults of the regime. | [default to List<String>]
**exceptionOnlyInstrumentTypes** | **List&lt;String&gt;** | The instrument types that are raised as an exception for review and never matched automatically. Letters and digits only, at most 100 entries. An instrument type cannot also be in inScopeInstrumentTypes. | [default to List<String>]
**includeDigitalAssets** | **Boolean** | Whether the loss deferral rule is applied to spot digital assets. Defaults to false if not specified. | [default to Boolean]
**taxYearEnd** | [**TaxpayerScopeTaxYearEnd**](TaxpayerScopeTaxYearEnd.md) |  | [default to TaxpayerScopeTaxYearEnd]
**equivalenceGroupDatasetId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**version** | [**Version**](Version.md) |  | [optional] [default to Version]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]

```java
import com.finbourne.lusid.model.TaxpayerScope;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable URI Href = URI.create("http://example.com/Href");
ResourceId Id = new ResourceId();
String DisplayName = "example DisplayName";
@jakarta.annotation.Nullable String Description = "example Description";
Integer WindowDaysBefore = new Integer("100.00");
Integer WindowDaysAfter = new Integer("100.00");
List<String> InScopeInstrumentTypes = new List<String>();
List<String> ExceptionOnlyInstrumentTypes = new List<String>();
Boolean IncludeDigitalAssets = true;
TaxpayerScopeTaxYearEnd TaxYearEnd = new TaxpayerScopeTaxYearEnd();
ResourceId EquivalenceGroupDatasetId = new ResourceId();
Version Version = new Version();
@jakarta.annotation.Nullable List<Link> Links = new List<Link>();


TaxpayerScope taxpayerScopeInstance = new TaxpayerScope()
    .Href(Href)
    .Id(Id)
    .DisplayName(DisplayName)
    .Description(Description)
    .WindowDaysBefore(WindowDaysBefore)
    .WindowDaysAfter(WindowDaysAfter)
    .InScopeInstrumentTypes(InScopeInstrumentTypes)
    .ExceptionOnlyInstrumentTypes(ExceptionOnlyInstrumentTypes)
    .IncludeDigitalAssets(IncludeDigitalAssets)
    .TaxYearEnd(TaxYearEnd)
    .EquivalenceGroupDatasetId(EquivalenceGroupDatasetId)
    .Version(Version)
    .Links(Links);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
