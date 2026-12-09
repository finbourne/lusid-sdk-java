# com.finbourne.lusid.model.RecInstanceNextAbsent
The first later instance whose latest run did not produce an exception, and that run.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instanceId** | [**RecInstanceId**](RecInstanceId.md) |  | [default to RecInstanceId]
**runNumber** | **Integer** | The run of that instance that did not produce the exception. | [default to Integer]
**runAsAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt datetime of that run, which is when the engine found that the exception was not produced. Filterable. | [default to OffsetDateTime]
**datesReconciled** | [**RecDatesReconciled**](RecDatesReconciled.md) |  | [default to RecDatesReconciled]

```java
import com.finbourne.lusid.model.RecInstanceNextAbsent;
import java.util.*;
import java.lang.System;
import java.net.URI;

RecInstanceId InstanceId = new RecInstanceId();
Integer RunNumber = new Integer("100.00");
OffsetDateTime RunAsAt = OffsetDateTime.now();
RecDatesReconciled DatesReconciled = new RecDatesReconciled();


RecInstanceNextAbsent recInstanceNextAbsentInstance = new RecInstanceNextAbsent()
    .InstanceId(InstanceId)
    .RunNumber(RunNumber)
    .RunAsAt(RunAsAt)
    .DatesReconciled(DatesReconciled);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
