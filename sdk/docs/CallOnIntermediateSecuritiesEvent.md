# com.finbourne.lusid.model.CallOnIntermediateSecuritiesEvent
CallOnIntermediateSecuritiesEvent event (EXRI), representing an exercise on intermediate securities resulting from an intermediate securities distribution.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**expiryDate** | [**OffsetDateTime**](OffsetDateTime.md) | The date on which the issue ends.  This is a required field, unless otherwise supplied via \&quot;EventDateStamps\&quot; in  the instrument event upsert request. | [optional] [default to OffsetDateTime]
**paymentDate** | [**OffsetDateTime**](OffsetDateTime.md) | The payment date of the event.  This is a required field, unless otherwise supplied via \&quot;EventDateStamps\&quot; in  the instrument event upsert request. | [optional] [default to OffsetDateTime]
**newInstrument** | [**NewInstrument**](NewInstrument.md) |  | [default to NewInstrument]
**unitsRatio** | [**UnitsRatio**](UnitsRatio.md) |  | [default to UnitsRatio]
**price** | **java.math.BigDecimal** | The price at which new units are purchased. | [default to java.math.BigDecimal]
**exerciseCurrency** | **String** | The currency of the exercise. | [default to String]
**optionExerciseElections** | [**List&lt;OptionExerciseElection&gt;**](OptionExerciseElection.md) | Option exercise election for this event. | [default to List<OptionExerciseElection>]
**lapseElections** | [**List&lt;LapseElection&gt;**](LapseElection.md) | Lapse election for this event. | [default to List<LapseElection>]
**oversubscribeElections** | [**List&lt;OversubscribeElection&gt;**](OversubscribeElection.md) | List of possible oversubscribe elections for this event (OVER) — subscribe for more than the entitled amount. | [optional] [default to List<OversubscribeElection>]
**sellEntitlementElections** | [**List&lt;SellEntitlementElection&gt;**](SellEntitlementElection.md) | List of possible sell-entitlement elections for this event (SLLE) — sell the intermediate securities rather than exercise. | [optional] [default to List<SellEntitlementElection>]
**unknownProceedsElections** | [**List&lt;UnknownProceedsElection&gt;**](UnknownProceedsElection.md) | List of possible unknown-proceeds elections for this event (UNKNOWN) — the outturn is not yet known. | [optional] [default to List<UnknownProceedsElection>]
**prorationRate** | **java.math.BigDecimal** | The proportion of the oversubscription (OVER) that the issuer accepted, from 0 to 1. Leave it empty until  the issuer announces it. While it is empty, only the exercise books. When it is supplied, the  oversubscription books the units instructed on the oversubscribe election multiplied by the units ratio and  this rate, rounded down. Only valid when the event has an oversubscribe election. | [optional] [default to java.math.BigDecimal]

```java
import com.finbourne.lusid.model.CallOnIntermediateSecuritiesEvent;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime ExpiryDate = OffsetDateTime.now();
OffsetDateTime PaymentDate = OffsetDateTime.now();
NewInstrument NewInstrument = new NewInstrument();
UnitsRatio UnitsRatio = new UnitsRatio();
java.math.BigDecimal Price = new java.math.BigDecimal("100.00");
String ExerciseCurrency = "example ExerciseCurrency";
List<OptionExerciseElection> OptionExerciseElections = new List<OptionExerciseElection>();
List<LapseElection> LapseElections = new List<LapseElection>();
@jakarta.annotation.Nullable List<OversubscribeElection> OversubscribeElections = new List<OversubscribeElection>();
@jakarta.annotation.Nullable List<SellEntitlementElection> SellEntitlementElections = new List<SellEntitlementElection>();
@jakarta.annotation.Nullable List<UnknownProceedsElection> UnknownProceedsElections = new List<UnknownProceedsElection>();
@jakarta.annotation.Nullable java.math.BigDecimal ProrationRate = new java.math.BigDecimal("100.00");


CallOnIntermediateSecuritiesEvent callOnIntermediateSecuritiesEventInstance = new CallOnIntermediateSecuritiesEvent()
    .ExpiryDate(ExpiryDate)
    .PaymentDate(PaymentDate)
    .NewInstrument(NewInstrument)
    .UnitsRatio(UnitsRatio)
    .Price(Price)
    .ExerciseCurrency(ExerciseCurrency)
    .OptionExerciseElections(OptionExerciseElections)
    .LapseElections(LapseElections)
    .OversubscribeElections(OversubscribeElections)
    .SellEntitlementElections(SellEntitlementElections)
    .UnknownProceedsElections(UnknownProceedsElections)
    .ProrationRate(ProrationRate);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
