# com.finbourne.lusid.model.AmortisationRecognition
The amortisation a holding recognised on a recognition date of its NAV type's schedule, one row per tax lot.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**recognitionDate** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**lots** | [**List&lt;RecognisedLotAmortisation&gt;**](RecognisedLotAmortisation.md) |  | [optional] [default to List<RecognisedLotAmortisation>]

```java
import com.finbourne.lusid.model.AmortisationRecognition;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime RecognitionDate = OffsetDateTime.now();
@jakarta.annotation.Nullable List<RecognisedLotAmortisation> Lots = new List<RecognisedLotAmortisation>();


AmortisationRecognition amortisationRecognitionInstance = new AmortisationRecognition()
    .RecognitionDate(RecognitionDate)
    .Lots(Lots);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
