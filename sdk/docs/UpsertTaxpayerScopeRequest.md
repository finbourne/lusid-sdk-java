# com.finbourne.lusid.model.UpsertTaxpayerScopeRequest
The request used to create a Taxpayer Scope, or to replace all of its options from an effective datetime.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**displayName** | **String** | The name of the taxpayer. Filterable. | [default to String]
**description** | **String** | A description of the taxpayer. Optional. Filterable. | [optional] [default to String]
**windowDaysBefore** | **Integer** | The number of days before a loss sale in which an acquisition is a replacement, from 0 to 365. Defaults to 30 if not specified. | [optional] [default to Integer]
**windowDaysAfter** | **Integer** | The number of days after a loss sale in which an acquisition is a replacement, from 0 to 365. Defaults to 30 if not specified. | [optional] [default to Integer]
**inScopeInstrumentTypes** | **List&lt;String&gt;** | The instrument types the loss deferral rule is applied to, for example &#39;Equity&#39;. Letters and digits only, at most 100 entries. An empty list leaves the choice to the defaults of the regime. | [optional] [default to List<String>]
**exceptionOnlyInstrumentTypes** | **List&lt;String&gt;** | The instrument types that are raised as an exception for review and never matched automatically. Letters and digits only, at most 100 entries. An instrument type cannot also be in inScopeInstrumentTypes. | [optional] [default to List<String>]
**includeDigitalAssets** | **Boolean** | Whether the loss deferral rule is applied to spot digital assets. Defaults to false if not specified. | [optional] [default to Boolean]
**taxYearEnd** | [**TaxpayerScopeTaxYearEnd**](TaxpayerScopeTaxYearEnd.md) |  | [optional] [default to TaxpayerScopeTaxYearEnd]
**equivalenceGroupDatasetId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**effectiveAt** | [**OffsetDateTime**](OffsetDateTime.md) | The effective datetime from which the options apply. Defaults to the current LUSID system datetime if not specified. | [optional] [default to OffsetDateTime]

```java
import com.finbourne.lusid.model.UpsertTaxpayerScopeRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

String DisplayName = "example DisplayName";
@jakarta.annotation.Nullable String Description = "example Description";
@jakarta.annotation.Nullable Integer WindowDaysBefore = new Integer("100.00");
@jakarta.annotation.Nullable Integer WindowDaysAfter = new Integer("100.00");
@jakarta.annotation.Nullable List<String> InScopeInstrumentTypes = new List<String>();
@jakarta.annotation.Nullable List<String> ExceptionOnlyInstrumentTypes = new List<String>();
@jakarta.annotation.Nullable Boolean IncludeDigitalAssets = true;
TaxpayerScopeTaxYearEnd TaxYearEnd = new TaxpayerScopeTaxYearEnd();
ResourceId EquivalenceGroupDatasetId = new ResourceId();
@jakarta.annotation.Nullable OffsetDateTime EffectiveAt = OffsetDateTime.now();


UpsertTaxpayerScopeRequest upsertTaxpayerScopeRequestInstance = new UpsertTaxpayerScopeRequest()
    .DisplayName(DisplayName)
    .Description(Description)
    .WindowDaysBefore(WindowDaysBefore)
    .WindowDaysAfter(WindowDaysAfter)
    .InScopeInstrumentTypes(InScopeInstrumentTypes)
    .ExceptionOnlyInstrumentTypes(ExceptionOnlyInstrumentTypes)
    .IncludeDigitalAssets(IncludeDigitalAssets)
    .TaxYearEnd(TaxYearEnd)
    .EquivalenceGroupDatasetId(EquivalenceGroupDatasetId)
    .EffectiveAt(EffectiveAt);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
