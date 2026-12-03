# com.finbourne.lusid.model.CashOnAccountEvent
Cash a pre-funded partner deposits ahead of capital calls, or withdraws, on a CapitalInterest. The fund holds  the cash as a liability to the partner (cash on account) until a call applies it. Mandatory participation  only, with no elections.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date** | [**OffsetDateTime**](OffsetDateTime.md) | The date the cash is deposited or withdrawn. The trade and settlement date of the generated transaction. This is a required field, unless otherwise supplied via \&quot;EventDateStamps\&quot; in the instrument event upsert request. | [optional] [default to OffsetDateTime]
**amount** | **java.math.BigDecimal** | The cash deposited or withdrawn, in the commitment currency. Must be greater than zero. | [default to java.math.BigDecimal]
**movement** | **String** | &#39;Deposit&#39; when the partner pays cash in on account ahead of its calls, raising the line&#39;s CashOnAccount balance; &#39;Withdrawal&#39; when cash on account is paid back to the partner, lowering it. Available values: Deposit, Withdrawal. | [default to String]
**currency** | **String** | The ISO 4217 currency of the amount, which must be the commitment currency of the line. | [default to String]
**reference** | **String** | A free-text payment reference. Optional and informational. | [optional] [default to String]

```java
import com.finbourne.lusid.model.CashOnAccountEvent;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime Date = OffsetDateTime.now();
java.math.BigDecimal Amount = new java.math.BigDecimal("100.00");
String Movement = "example Movement";
String Currency = "example Currency";
@jakarta.annotation.Nullable String Reference = "example Reference";


CashOnAccountEvent cashOnAccountEventInstance = new CashOnAccountEvent()
    .Date(Date)
    .Amount(Amount)
    .Movement(Movement)
    .Currency(Currency)
    .Reference(Reference);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
