# com.finbourne.lusid.model.CashDividendInstalment
One instalment of a CashElection on a CashDividendEvent: a part of the election's dividend rate that pays on  its own date. An instalment whose payment date is not yet announced stays on the event and counts toward the  election's rate, but books nothing until the date is added.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instalmentKey** | **String** | Identity of the instalment within its election, unique per election. Carried into the generated transaction id, so amending one instalment leaves the others&#39; transactions unchanged. | [default to String]
**dividendRate** | **java.math.BigDecimal** | Per-unit amount of this instalment, in the parent election&#39;s dividend currency. | [default to java.math.BigDecimal]
**paymentDate** | [**OffsetDateTime**](OffsetDateTime.md) | The date this instalment pays, on or after the event&#39;s exDate. Omit it while the date is not yet announced: the instalment then books nothing until the event is upserted again with the date. | [optional] [default to OffsetDateTime]

```java
import com.finbourne.lusid.model.CashDividendInstalment;
import java.util.*;
import java.lang.System;
import java.net.URI;

String InstalmentKey = "example InstalmentKey";
java.math.BigDecimal DividendRate = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable OffsetDateTime PaymentDate = OffsetDateTime.now();


CashDividendInstalment cashDividendInstalmentInstance = new CashDividendInstalment()
    .InstalmentKey(InstalmentKey)
    .DividendRate(DividendRate)
    .PaymentDate(PaymentDate);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
