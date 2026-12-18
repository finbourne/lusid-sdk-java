# com.finbourne.lusid.model.RecLinkedResult
A rec result of a different rec type whose items share an identifier with this result's items, the keys that  established the link, and the instance whose run established it. Links are symmetric: the linked result carries  one back with the same linkedInInstance.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **String** | The id of the linked result, as carried in that result&#39;s own id field, e.g. &#39;CashHolding-break-3&#39;. Unique within the linked result&#39;s own instance. | [default to String]
**recType** | **String** | The rec type of the linked result. Always differs from this result&#39;s rec type. Available values: Holding, CashHolding, Valuation, InputTransaction, OutputTransaction, SettlementActivity, External, Instrument, LegalEntity, Portfolio, CustomEntity, Person. | [default to String]
**linkedBy** | [**RecLinkedBy**](RecLinkedBy.md) |  | [default to RecLinkedBy]
**instance** | [**RecLinkedResultInstance**](RecLinkedResultInstance.md) |  | [default to RecLinkedResultInstance]
**linkedInInstance** | [**RecInstanceId**](RecInstanceId.md) |  | [default to RecInstanceId]

```java
import com.finbourne.lusid.model.RecLinkedResult;
import java.util.*;
import java.lang.System;
import java.net.URI;

String Id = "example Id";
String RecType = "example RecType";
RecLinkedBy LinkedBy = new RecLinkedBy();
RecLinkedResultInstance Instance = new RecLinkedResultInstance();
RecInstanceId LinkedInInstance = new RecInstanceId();


RecLinkedResult recLinkedResultInstance = new RecLinkedResult()
    .Id(Id)
    .RecType(RecType)
    .LinkedBy(LinkedBy)
    .Instance(Instance)
    .LinkedInInstance(LinkedInInstance);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
