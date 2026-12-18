# com.finbourne.lusid.model.TaxLateChangeFigure

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **String** | The name of the figure. Available values: LineA, LineD, LineLR, LedgerCapitalGainLoss. | [default to String]
**description** | **String** | A description of the figure. | [default to String]
**before** | **java.math.BigDecimal** | The figure as the return was finalised. | [default to java.math.BigDecimal]
**after** | **java.math.BigDecimal** | The figure as it stands at asAt. | [default to java.math.BigDecimal]
**change** | **java.math.BigDecimal** | The figure as it stands less the figure as finalised. | [default to java.math.BigDecimal]

```java
import com.finbourne.lusid.model.TaxLateChangeFigure;
import java.util.*;
import java.lang.System;
import java.net.URI;

String Name = "example Name";
String Description = "example Description";
java.math.BigDecimal Before = new java.math.BigDecimal("100.00");
java.math.BigDecimal After = new java.math.BigDecimal("100.00");
java.math.BigDecimal Change = new java.math.BigDecimal("100.00");


TaxLateChangeFigure taxLateChangeFigureInstance = new TaxLateChangeFigure()
    .Name(Name)
    .Description(Description)
    .Before(Before)
    .After(After)
    .Change(Change);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
