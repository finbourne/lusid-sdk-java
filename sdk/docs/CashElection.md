# com.finbourne.lusid.model.CashElection
Cash election for Events that result in a cash payment.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**electionKey** | **String** | Unique key used to identify this election. | [default to String]
**exchangeRate** | **java.math.BigDecimal** | The exchange rate if this is not the declared CashElection. Defaults to 1 if Election is Declared. | [optional] [default to java.math.BigDecimal]
**dividendRate** | **java.math.BigDecimal** | The payment rate for this CashElection. | [optional] [default to java.math.BigDecimal]
**isChosen** | **Boolean** | Has this election been chosen. Only one Election may be Chosen per Event. | [optional] [default to Boolean]
**isDeclared** | **Boolean** | Is this the declared CashElection. Only one Election may be Declared per Event. | [optional] [default to Boolean]
**isDefault** | **Boolean** | Is this election the default. Only one Election may be Default per Event | [optional] [default to Boolean]
**dividendCurrency** | **String** | The payment currency for this CashElection. | [default to String]
**paymentDate** | [**OffsetDateTime**](OffsetDateTime.md) | Optional option-level payment date. When set, it takes precedence over the event-level payment date; when omitted, the event-level payment date applies. | [optional] [default to OffsetDateTime]
**rateBreakdown** | [**List&lt;RateBreakdownComponent&gt;**](RateBreakdownComponent.md) | Optional tax-characterised payout lines for this election (CashDividendEvent only). When absent or empty, the election produces a single standard payment. | [optional] [default to List<RateBreakdownComponent>]
**instalments** | [**List&lt;CashDividendInstalment&gt;**](CashDividendInstalment.md) | Optional instalments for this election (CashDividendEvent only). Each pays its part of the dividend rate on its own payment date, as its own transaction. The instalment rates must sum to the election&#39;s dividendRate, the event&#39;s paymentDate must be the latest instalment paymentDate, and at least one instalment must be dated. An instalment without a paymentDate books nothing until the date is added. When absent or empty, the election pays once on its payment date. Not combined with rateBreakdown or with an election-level paymentDate. | [optional] [default to List<CashDividendInstalment>]

```java
import com.finbourne.lusid.model.CashElection;
import java.util.*;
import java.lang.System;
import java.net.URI;

String ElectionKey = "example ElectionKey";
@jakarta.annotation.Nullable java.math.BigDecimal ExchangeRate = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal DividendRate = new java.math.BigDecimal("100.00");
Boolean IsChosen = true;
Boolean IsDeclared = true;
Boolean IsDefault = true;
String DividendCurrency = "example DividendCurrency";
@jakarta.annotation.Nullable OffsetDateTime PaymentDate = OffsetDateTime.now();
@jakarta.annotation.Nullable List<RateBreakdownComponent> RateBreakdown = new List<RateBreakdownComponent>();
@jakarta.annotation.Nullable List<CashDividendInstalment> Instalments = new List<CashDividendInstalment>();


CashElection cashElectionInstance = new CashElection()
    .ElectionKey(ElectionKey)
    .ExchangeRate(ExchangeRate)
    .DividendRate(DividendRate)
    .IsChosen(IsChosen)
    .IsDeclared(IsDeclared)
    .IsDefault(IsDefault)
    .DividendCurrency(DividendCurrency)
    .PaymentDate(PaymentDate)
    .RateBreakdown(RateBreakdown)
    .Instalments(Instalments);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
