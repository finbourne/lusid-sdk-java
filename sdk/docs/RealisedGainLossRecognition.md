# com.finbourne.lusid.model.RealisedGainLossRecognition
For a sale on a NAV type that recognises amortisation on a schedule: the amortisation the sold units had recognised  at the last recognition date before the sale, and the catch-up the sale realises on top of it. Together they are  the sale's realised amortisation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**recognitionDate** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**previouslyRecognised** | [**AmortisationComponents**](AmortisationComponents.md) |  | [optional] [default to AmortisationComponents]
**previouslyRecognisedPortfolioCcy** | [**AmortisationComponents**](AmortisationComponents.md) |  | [optional] [default to AmortisationComponents]
**catchUp** | [**AmortisationComponents**](AmortisationComponents.md) |  | [optional] [default to AmortisationComponents]
**catchUpPortfolioCcy** | [**AmortisationComponents**](AmortisationComponents.md) |  | [optional] [default to AmortisationComponents]

```java
import com.finbourne.lusid.model.RealisedGainLossRecognition;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime RecognitionDate = OffsetDateTime.now();
AmortisationComponents PreviouslyRecognised = new AmortisationComponents();
AmortisationComponents PreviouslyRecognisedPortfolioCcy = new AmortisationComponents();
AmortisationComponents CatchUp = new AmortisationComponents();
AmortisationComponents CatchUpPortfolioCcy = new AmortisationComponents();


RealisedGainLossRecognition realisedGainLossRecognitionInstance = new RealisedGainLossRecognition()
    .RecognitionDate(RecognitionDate)
    .PreviouslyRecognised(PreviouslyRecognised)
    .PreviouslyRecognisedPortfolioCcy(PreviouslyRecognisedPortfolioCcy)
    .CatchUp(CatchUp)
    .CatchUpPortfolioCcy(CatchUpPortfolioCcy);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
