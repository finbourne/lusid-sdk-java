# com.finbourne.lusid.model.WithholdingTaxDeMinimisCutOff

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**relationalDatasetDefinitionId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**portfolio** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**taxMarket** | **String** | The tax market the cut-off applies to: the country of the instrument that paid the income, not the tax country of the holder. It is compared exactly and case-sensitively, and it is not trimmed. Omitted for a cut-off that applies to every tax market. | [optional] [default to String]
**instrumentType** | **String** | The instrument type the cut-off applies to: your own class of the instrument that paid the income, the same value as in your withholding tax rate datasets. It is compared exactly and case-sensitively, and it is not trimmed. Omitted for a cut-off that applies to every instrument type. | [optional] [default to String]
**effectiveAt** | [**OffsetDateTime**](OffsetDateTime.md) | The effective datetime from which the cut-off applies. | [default to OffsetDateTime]
**cutOffAmount** | **java.math.BigDecimal** | The cut-off amount, in the cut-off&#39;s base currency. A withholding tax reclaim claim is de minimis when its outstanding amount, in the base currency of its portfolio at the trade-date rate, is at or below this amount. It must not be negative. At zero, no claim with an amount outstanding is de minimis. | [default to java.math.BigDecimal]
**effectiveAtEntered** | **String** | The effectiveAt datetime as entered when the DataPoint was created. | [default to String]
**dataPointVersion** | [**DataPointVersion**](DataPointVersion.md) |  | [optional] [default to DataPointVersion]
**baseCurrency** | **String** | The base currency of the portfolios the cut-off applies to, which is the currency of the cut-off amount. The cut-off applies only to a portfolio with this base currency, and its amount is never converted. It is compared exactly and case-sensitively. | [default to String]

```java
import com.finbourne.lusid.model.WithholdingTaxDeMinimisCutOff;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId RelationalDatasetDefinitionId = new ResourceId();
ResourceId Portfolio = new ResourceId();
@jakarta.annotation.Nullable String TaxMarket = "example TaxMarket";
@jakarta.annotation.Nullable String InstrumentType = "example InstrumentType";
OffsetDateTime EffectiveAt = OffsetDateTime.now();
java.math.BigDecimal CutOffAmount = new java.math.BigDecimal("100.00");
String EffectiveAtEntered = "example EffectiveAtEntered";
DataPointVersion DataPointVersion = new DataPointVersion();
String BaseCurrency = "example BaseCurrency";


WithholdingTaxDeMinimisCutOff withholdingTaxDeMinimisCutOffInstance = new WithholdingTaxDeMinimisCutOff()
    .RelationalDatasetDefinitionId(RelationalDatasetDefinitionId)
    .Portfolio(Portfolio)
    .TaxMarket(TaxMarket)
    .InstrumentType(InstrumentType)
    .EffectiveAt(EffectiveAt)
    .CutOffAmount(CutOffAmount)
    .EffectiveAtEntered(EffectiveAtEntered)
    .DataPointVersion(DataPointVersion)
    .BaseCurrency(BaseCurrency);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
