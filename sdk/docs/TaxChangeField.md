# com.finbourne.lusid.model.TaxChangeField

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **String** | The name of the figure, for example Units, Cost, IndexedCost, ChargeableGain, Amount, ProvisionAmount, Status or Leaf. | [default to String]
**before** | **java.math.BigDecimal** | The figure at fromAsAt, where it is a number. Absent when the item was not known at fromAsAt. | [optional] [default to java.math.BigDecimal]
**after** | **java.math.BigDecimal** | The figure at toAsAt, where it is a number. Absent when the item was not known at toAsAt. | [optional] [default to java.math.BigDecimal]
**beforeText** | **String** | The figure at fromAsAt, where it is not a number. Absent when the item was not known at fromAsAt. | [optional] [default to String]
**afterText** | **String** | The figure at toAsAt, where it is not a number. Absent when the item was not known at toAsAt. | [optional] [default to String]
**changed** | **Boolean** | Whether the figure differs between the two as-at times. | [default to Boolean]

```java
import com.finbourne.lusid.model.TaxChangeField;
import java.util.*;
import java.lang.System;
import java.net.URI;

String Name = "example Name";
@jakarta.annotation.Nullable java.math.BigDecimal Before = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal After = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable String BeforeText = "example BeforeText";
@jakarta.annotation.Nullable String AfterText = "example AfterText";
Boolean Changed = true;


TaxChangeField taxChangeFieldInstance = new TaxChangeField()
    .Name(Name)
    .Before(Before)
    .After(After)
    .BeforeText(BeforeText)
    .AfterText(AfterText)
    .Changed(Changed);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
