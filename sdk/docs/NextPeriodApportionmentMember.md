# com.finbourne.lusid.model.NextPeriodApportionmentMember
One share class's factor, with the opening NAV and dealing it comes from where its method splits by them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**shareClassShortCode** | **String** | The short code of the share class. | [default to String]
**openingNav** | **java.math.BigDecimal** | The share class&#39;s NAV at the valuation point, which opens the next period. Absent where the method does not split by it. | [optional] [default to java.math.BigDecimal]
**dealing** | **java.math.BigDecimal** | The share class&#39;s net dealing booked in the next period when the factors were recalculated: subscriptions, redemptions, switches and distribution reinvestments. Absent where the method does not split by it. | [optional] [default to java.math.BigDecimal]
**baseValue** | **java.math.BigDecimal** | The value the factor is the share class&#39;s part of: for prior NAV plus dealing, the opening NAV plus the dealing. Absent for a method that sets the factor directly. | [optional] [default to java.math.BigDecimal]
**factor** | **java.math.BigDecimal** | The share class&#39;s part of the next period&#39;s income for withholding tax. | [default to java.math.BigDecimal]

```java
import com.finbourne.lusid.model.NextPeriodApportionmentMember;
import java.util.*;
import java.lang.System;
import java.net.URI;

String ShareClassShortCode = "example ShareClassShortCode";
@jakarta.annotation.Nullable java.math.BigDecimal OpeningNav = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal Dealing = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal BaseValue = new java.math.BigDecimal("100.00");
java.math.BigDecimal Factor = new java.math.BigDecimal("100.00");


NextPeriodApportionmentMember nextPeriodApportionmentMemberInstance = new NextPeriodApportionmentMember()
    .ShareClassShortCode(ShareClassShortCode)
    .OpeningNav(OpeningNav)
    .Dealing(Dealing)
    .BaseValue(BaseValue)
    .Factor(Factor);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
