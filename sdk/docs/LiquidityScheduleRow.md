# com.finbourne.lusid.model.LiquidityScheduleRow
How fast the holdings a row matches can be sold or redeemed under a scenario. Rows are read in order and only  the first row that matches a holding applies to it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **String** | The code of the row, unique within the schedule. Reported as the rule on each holding the row matches. | [default to String]
**instrumentFilter** | **String** | A filter in the language of a price shift&#39;s filter, read against each valuation row; scope and identifiers[...] are not supported. The row may also be read directly with AddressKeys[...], for example AddressKeys[CustodianAccount/CustodianAccountId/Code]. When omitted the row matches every holding. | [optional] [default to String]
**frequency** | **String** | How often the holding can be sold or redeemed, as a positive tenor such as &#39;1M&#39; or &#39;1BD&#39;, where BD counts weekdays. | [optional] [default to String]
**notice** | **String** | The notice needed before a window, as a positive tenor. Omit for no notice. | [optional] [default to String]
**settlement** | **String** | The time from a window to cash, as a positive tenor. Omit for cash on the window date. | [optional] [default to String]
**fractionPerWindow** | **java.math.BigDecimal** | The share of the holding&#39;s value that can leave in one window, above 0 and up to 1. | [optional] [default to java.math.BigDecimal]
**suspendedFor** | **String** | No window opens before the effective date plus this positive tenor. | [optional] [default to String]

```java
import com.finbourne.lusid.model.LiquidityScheduleRow;
import java.util.*;
import java.lang.System;
import java.net.URI;

String Code = "example Code";
@jakarta.annotation.Nullable String InstrumentFilter = "example InstrumentFilter";
@jakarta.annotation.Nullable String Frequency = "example Frequency";
@jakarta.annotation.Nullable String Notice = "example Notice";
@jakarta.annotation.Nullable String Settlement = "example Settlement";
@jakarta.annotation.Nullable java.math.BigDecimal FractionPerWindow = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable String SuspendedFor = "example SuspendedFor";


LiquidityScheduleRow liquidityScheduleRowInstance = new LiquidityScheduleRow()
    .Code(Code)
    .InstrumentFilter(InstrumentFilter)
    .Frequency(Frequency)
    .Notice(Notice)
    .Settlement(Settlement)
    .FractionPerWindow(FractionPerWindow)
    .SuspendedFor(SuspendedFor);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
