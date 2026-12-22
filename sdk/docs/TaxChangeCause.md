# com.finbourne.lusid.model.TaxChangeCause

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **String** | The kind of change. Available values: TransactionAdded, TransactionAmended, TransactionCancelled, InstrumentEvent, Price, Classification, Override, ConfigurationVersion, Acknowledgement. Price and ConfigurationVersion are never produced, and further values may be added. | [default to String]
**id** | **String** | The identifier of the change: the transaction id for a transaction cause, the instrument event id for an InstrumentEvent, instrument:property for a Classification or an Override, and the row&#39;s itemId for an Acknowledgement. | [default to String]
**description** | **String** | A description of the change. The reason given, for an Acknowledgement. | [default to String]
**portfolio** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**userId** | **String** | The user who made the change. Absent where the records do not carry it. | [optional] [default to String]
**asAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt the change was made at. Absent where the records do not carry it. | [optional] [default to OffsetDateTime]

```java
import com.finbourne.lusid.model.TaxChangeCause;
import java.util.*;
import java.lang.System;
import java.net.URI;

String Type = "example Type";
String Id = "example Id";
String Description = "example Description";
ResourceId Portfolio = new ResourceId();
@jakarta.annotation.Nullable String UserId = "example UserId";
@jakarta.annotation.Nullable OffsetDateTime AsAt = OffsetDateTime.now();


TaxChangeCause taxChangeCauseInstance = new TaxChangeCause()
    .Type(Type)
    .Id(Id)
    .Description(Description)
    .Portfolio(Portfolio)
    .UserId(UserId)
    .AsAt(AsAt);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
