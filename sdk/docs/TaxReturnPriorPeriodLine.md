# com.finbourne.lusid.model.TaxReturnPriorPeriodLine

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**periodId** | **String** | The label of the earlier period the line is for. | [optional] [default to String]
**lineA** | **java.math.BigDecimal** | Line A of the earlier period as its records now give it, less line A as filed, less any part an earlier return already carried. | [optional] [default to java.math.BigDecimal]
**lineD** | **java.math.BigDecimal** | The deemed-disposal instalments of the earlier period as its records now give them, less those filed, less any part an earlier return already carried. | [optional] [default to java.math.BigDecimal]
**lineLR** | **java.math.BigDecimal** | Line LR of the earlier period as its records now give it, less line LR as filed, less any part an earlier return already carried. | [optional] [default to java.math.BigDecimal]
**total** | **java.math.BigDecimal** | The sum of the line A, line D and line LR differences for the earlier period. | [optional] [default to java.math.BigDecimal]

```java
import com.finbourne.lusid.model.TaxReturnPriorPeriodLine;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String PeriodId = "example PeriodId";
java.math.BigDecimal LineA = new java.math.BigDecimal("100.00");
java.math.BigDecimal LineD = new java.math.BigDecimal("100.00");
java.math.BigDecimal LineLR = new java.math.BigDecimal("100.00");
java.math.BigDecimal Total = new java.math.BigDecimal("100.00");


TaxReturnPriorPeriodLine taxReturnPriorPeriodLineInstance = new TaxReturnPriorPeriodLine()
    .PeriodId(PeriodId)
    .LineA(LineA)
    .LineD(LineD)
    .LineLR(LineLR)
    .Total(Total);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
