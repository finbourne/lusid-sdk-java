# com.finbourne.lusid.model.TaxLateChangeAcknowledgementRequest
A request to acknowledge the late changes to a tax period: the period, the digest of the impact that was read and  the reason the changes are accepted.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**taxPeriod** | **String** | The tax period whose late changes are acknowledged: a calendar year as four digits. | [default to String]
**impactDigest** | **String** | The impactDigest of the impact that was read with GetTaxLateChangeImpact. The request is refused when it is not the digest of the late changes as they stand now. | [default to String]
**reason** | **String** | The reason the late changes are accepted. It is kept on the acknowledgement. | [default to String]

```java
import com.finbourne.lusid.model.TaxLateChangeAcknowledgementRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

String TaxPeriod = "example TaxPeriod";
String ImpactDigest = "example ImpactDigest";
String Reason = "example Reason";


TaxLateChangeAcknowledgementRequest taxLateChangeAcknowledgementRequestInstance = new TaxLateChangeAcknowledgementRequest()
    .TaxPeriod(TaxPeriod)
    .ImpactDigest(ImpactDigest)
    .Reason(Reason);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
