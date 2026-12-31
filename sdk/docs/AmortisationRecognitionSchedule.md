# com.finbourne.lusid.model.AmortisationRecognitionSchedule
The points at which a portfolio recognises the amortisation its holdings accrue. Between two of them a holding  keeps the amortised cost of the last one, and what it has accrued since is reported as unrecognised. A disposal  recognises what the units disposed of had accrued. A schedule applies from the effective date it is set at, and  a later change leaves the recognition dates before it as they were.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**frequency** | **String** | Available values: Continuous, Daily, Weekly, Fortnightly, Monthly, Quarterly, SemiAnnual, Annual, DisposalOnly. | [optional] [default to String]
**referenceDay** | **String** | Available values: Sunday, Monday, Tuesday, Wednesday, Thursday, Friday, Saturday. | [optional] [default to String]
**yearEndMonth** | **Integer** |  | [optional] [default to Integer]

```java
import com.finbourne.lusid.model.AmortisationRecognitionSchedule;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String Frequency = "example Frequency";
@jakarta.annotation.Nullable String ReferenceDay = "example ReferenceDay";
@jakarta.annotation.Nullable Integer YearEndMonth = new Integer("100.00");


AmortisationRecognitionSchedule amortisationRecognitionScheduleInstance = new AmortisationRecognitionSchedule()
    .Frequency(Frequency)
    .ReferenceDay(ReferenceDay)
    .YearEndMonth(YearEndMonth);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
