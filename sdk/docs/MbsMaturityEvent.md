# com.finbourne.lusid.model.MbsMaturityEvent
The face of an asset-backed bond still outstanding at its maturity, after the maturity-date principal paydown: its  pool factor did not reach zero. It books before the maturity closes the position.  Mandatory participation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**maturityDate** | [**OffsetDateTime**](OffsetDateTime.md) | The maturity date of the bond, on which the face still outstanding is recorded.  This is a required field, unless otherwise supplied via \&quot;EventDateStamps\&quot; in  the instrument event upsert request. | [optional] [default to OffsetDateTime]
**currency** | **String** | The currency the outstanding face is expressed in. | [default to String]
**outstandingPoolFactor** | **java.math.BigDecimal** | The pool factor still outstanding after the maturity-date principal paydown. | [default to java.math.BigDecimal]
**outstandingPerUnit** | **java.math.BigDecimal** | The face still outstanding for each unit of the bond held on the maturity date. | [default to java.math.BigDecimal]
**paymentDate** | [**OffsetDateTime**](OffsetDateTime.md) | The date the outstanding face settles: the payment date of the bond&#39;s final principal paydown, after any  principal payment lag. When not set, it settles on the maturity date. | [optional] [default to OffsetDateTime]
**exDate** | [**OffsetDateTime**](OffsetDateTime.md) | The date the holding is entitled to the outstanding face: the ex date of the bond&#39;s final principal paydown,  which is the final period end under a pay delay. When not set, it is the maturity date. | [optional] [default to OffsetDateTime]

```java
import com.finbourne.lusid.model.MbsMaturityEvent;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime MaturityDate = OffsetDateTime.now();
String Currency = "example Currency";
java.math.BigDecimal OutstandingPoolFactor = new java.math.BigDecimal("100.00");
java.math.BigDecimal OutstandingPerUnit = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable OffsetDateTime PaymentDate = OffsetDateTime.now();
@jakarta.annotation.Nullable OffsetDateTime ExDate = OffsetDateTime.now();


MbsMaturityEvent mbsMaturityEventInstance = new MbsMaturityEvent()
    .MaturityDate(MaturityDate)
    .Currency(Currency)
    .OutstandingPoolFactor(OutstandingPoolFactor)
    .OutstandingPerUnit(OutstandingPerUnit)
    .PaymentDate(PaymentDate)
    .ExDate(ExDate);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
