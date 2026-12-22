# com.finbourne.lusid.model.TaxChange

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **String** | An identifier unique within a read, built from the level and the item id. | [default to String]
**level** | **String** | The level of the tax records the item sits at. Available values: ReturnLine, Provision, PoolRecord, Holding, DisposalMatch, Classification, Acknowledgement. A Provision is that of one valuation point of the Tax NAV type and a Classification that of one instrument. An Acknowledgement is not a tax record: it is an acknowledgement of the late changes to a Final return, always Added, with the digest acknowledged and the reason as its fields and who acknowledged and when on its cause. | [default to String]
**itemId** | **String** | The identity of the item within its level, the same at both as-at times. Pass it as itemId, with the level, to compare the one item. A ReturnLine is LineA, LineD or LineLR; a Provision is navTypeCode:valuationPointCode; a Holding is portfolioScope/portfolioCode:instrument; a PoolRecord is a Holding&#39;s id followed by :role; a DisposalMatch is portfolioScope/portfolioCode:transactionId:instrument:matchRule; a Classification is the instrument; an Acknowledgement is its place among the period&#39;s acknowledgements, as six digits. | [default to String]
**changeType** | **String** | How the item differs between the two as-at times. Available values: Added (known only at toAsAt), Removed (known only at fromAsAt), Changed. | [default to String]
**taxPeriod** | [**TaxAccountingPeriod**](TaxAccountingPeriod.md) |  | [default to TaxAccountingPeriod]
**periodClosed** | **Boolean** | Whether the period&#39;s tax return was Final at toAsAt. | [default to Boolean]
**portfolio** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**instrumentId** | **String** | The LUSID unique identifier of the item&#39;s instrument. Absent for an item with no instrument. | [optional] [default to String]
**instrumentName** | **String** | The name of the item&#39;s instrument at toAsAt. Absent for an item with no instrument. | [optional] [default to String]
**description** | **String** | A description of the item. | [default to String]
**fields** | [**List&lt;TaxChangeField&gt;**](TaxChangeField.md) | Every figure of the item at the two as-at times, whether or not it changed. | [default to List<TaxChangeField>]
**causes** | [**List&lt;TaxChangeCause&gt;**](TaxChangeCause.md) | The changes written after fromAsAt and no later than toAsAt that explain the row. Empty where no cause can be attributed. More than one where several changes explain it. | [default to List<TaxChangeCause>]

```java
import com.finbourne.lusid.model.TaxChange;
import java.util.*;
import java.lang.System;
import java.net.URI;

String Id = "example Id";
String Level = "example Level";
String ItemId = "example ItemId";
String ChangeType = "example ChangeType";
TaxAccountingPeriod TaxPeriod = new TaxAccountingPeriod();
Boolean PeriodClosed = true;
ResourceId Portfolio = new ResourceId();
@jakarta.annotation.Nullable String InstrumentId = "example InstrumentId";
@jakarta.annotation.Nullable String InstrumentName = "example InstrumentName";
String Description = "example Description";
List<TaxChangeField> Fields = new List<TaxChangeField>();
List<TaxChangeCause> Causes = new List<TaxChangeCause>();


TaxChange taxChangeInstance = new TaxChange()
    .Id(Id)
    .Level(Level)
    .ItemId(ItemId)
    .ChangeType(ChangeType)
    .TaxPeriod(TaxPeriod)
    .PeriodClosed(PeriodClosed)
    .Portfolio(Portfolio)
    .InstrumentId(InstrumentId)
    .InstrumentName(InstrumentName)
    .Description(Description)
    .Fields(Fields)
    .Causes(Causes);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
