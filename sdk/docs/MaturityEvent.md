# com.finbourne.lusid.model.MaturityEvent
Definition of a Maturity Event  This is an event that describes the maturity of the instrument.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**maturityDate** | [**OffsetDateTime**](OffsetDateTime.md) | Maturity date of the instrument  This is a required field, unless otherwise supplied via \&quot;EventDateStamps\&quot; in  the instrument event upsert request. | [optional] [default to OffsetDateTime]
**paymentDate** | [**OffsetDateTime**](OffsetDateTime.md) | The date on which the final payments of the instrument (principal and interest) are made. The maturity  date is their ex date and is never adjusted; the payment date is the instrument&#39;s final payment date,  business-day adjusted and lagged as the schedule has it. Equal to the maturity date when the instrument has  no schedule or its final payment falls on the maturity date. Optional on input: defaults to the maturity date. | [optional] [default to OffsetDateTime]

```java
import com.finbourne.lusid.model.MaturityEvent;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime MaturityDate = OffsetDateTime.now();
@jakarta.annotation.Nullable OffsetDateTime PaymentDate = OffsetDateTime.now();


MaturityEvent maturityEventInstance = new MaturityEvent()
    .MaturityDate(MaturityDate)
    .PaymentDate(PaymentDate);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
