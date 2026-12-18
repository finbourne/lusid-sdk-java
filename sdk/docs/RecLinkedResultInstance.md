# com.finbourne.lusid.model.RecLinkedResultInstance
The home instance of a linked result, with its asAtInstantiated.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instanceId** | [**RecInstanceId**](RecInstanceId.md) |  | [default to RecInstanceId]
**asAtInstantiated** | [**OffsetDateTime**](OffsetDateTime.md) | The asAtInstantiated of the linked result&#39;s home instance, so the instance can be labelled without a lookup. | [default to OffsetDateTime]

```java
import com.finbourne.lusid.model.RecLinkedResultInstance;
import java.util.*;
import java.lang.System;
import java.net.URI;

RecInstanceId InstanceId = new RecInstanceId();
OffsetDateTime AsAtInstantiated = OffsetDateTime.now();


RecLinkedResultInstance recLinkedResultInstanceInstance = new RecLinkedResultInstance()
    .InstanceId(InstanceId)
    .AsAtInstantiated(AsAtInstantiated);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
