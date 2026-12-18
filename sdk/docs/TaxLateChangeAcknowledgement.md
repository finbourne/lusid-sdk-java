# com.finbourne.lusid.model.TaxLateChangeAcknowledgement

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**impactDigest** | **String** | The digest of the late changes that were acknowledged. | [default to String]
**acknowledgedAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt the late changes were acknowledged at. | [default to OffsetDateTime]
**userId** | **String** | The user who acknowledged the late changes. | [default to String]
**reason** | **String** | The reason given for the acknowledgement. | [optional] [default to String]

```java
import com.finbourne.lusid.model.TaxLateChangeAcknowledgement;
import java.util.*;
import java.lang.System;
import java.net.URI;

String ImpactDigest = "example ImpactDigest";
OffsetDateTime AcknowledgedAt = OffsetDateTime.now();
String UserId = "example UserId";
@jakarta.annotation.Nullable String Reason = "example Reason";


TaxLateChangeAcknowledgement taxLateChangeAcknowledgementInstance = new TaxLateChangeAcknowledgement()
    .ImpactDigest(ImpactDigest)
    .AcknowledgedAt(AcknowledgedAt)
    .UserId(UserId)
    .Reason(Reason);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
