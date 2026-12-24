# com.finbourne.lusid.model.PartnerAllocationTableRow
One row of a partner allocation table: the amount of the period's profit and loss in one allocation bucket that  an investor record takes exactly.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**investorRecordId** | **String** | The investor record the amount is for. | [default to String]
**bucket** | **String** | The allocation bucket of the fund&#39;s allocation bucket set the amount is in. | [default to String]
**amount** | **java.math.BigDecimal** | The amount the investor record takes exactly, in the fund&#39;s currency, signed as the partner&#39;s capital moves. | [default to java.math.BigDecimal]
**lineId** | **String** | The register line the amount is for, where the row names one. | [optional] [default to String]
**currency** | **String** | The currency of the amount, where the row states one. The amount is in the fund&#39;s currency, so a dry run refuses a row that states another. | [optional] [default to String]

```java
import com.finbourne.lusid.model.PartnerAllocationTableRow;
import java.util.*;
import java.lang.System;
import java.net.URI;

String InvestorRecordId = "example InvestorRecordId";
String Bucket = "example Bucket";
java.math.BigDecimal Amount = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable String LineId = "example LineId";
@jakarta.annotation.Nullable String Currency = "example Currency";


PartnerAllocationTableRow partnerAllocationTableRowInstance = new PartnerAllocationTableRow()
    .InvestorRecordId(InvestorRecordId)
    .Bucket(Bucket)
    .Amount(Amount)
    .LineId(LineId)
    .Currency(Currency);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
