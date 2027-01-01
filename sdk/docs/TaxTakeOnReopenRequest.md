# com.finbourne.lusid.model.TaxTakeOnReopenRequest
A request to reopen a signed-off chargeable gains take-on.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reason** | **String** | The reason for reopening the take-on. It is kept on the take-on&#39;s history. | [default to String]

```java
import com.finbourne.lusid.model.TaxTakeOnReopenRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

String Reason = "example Reason";


TaxTakeOnReopenRequest taxTakeOnReopenRequestInstance = new TaxTakeOnReopenRequest()
    .Reason(Reason);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
