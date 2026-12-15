# com.finbourne.lusid.model.BuiltCurveBondFit
How well a curve fitted to bonds prices one of them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**index** | **Integer** | The position of the bond among the constituents of the curve, from zero. | [optional] [default to Integer]
**input** | **String** | The bond, by its position and its identifiers. | [optional] [default to String]
**maturity** | [**OffsetDateTime**](OffsetDateTime.md) | The date of the last cash flow of the bond. | [optional] [default to OffsetDateTime]
**priceResidual** | **java.math.BigDecimal** | The dirty price the curve was fitted to less the dirty price the fitted curve gives the bond, per 100 of face value. | [optional] [default to java.math.BigDecimal]
**yieldResidual** | **java.math.BigDecimal** | The yield at the price the curve was fitted to less the yield at the price the fitted curve gives the bond,  continuously compounded, as a decimal: 0.0001 is one basis point. | [optional] [default to java.math.BigDecimal]
**insideBand** | **Boolean** | Whether the fitted curve prices the bond inside its band. | [optional] [default to Boolean]
**outlier** | **Boolean** | Whether the bond was flagged as an outlier and left out of the fit. | [optional] [default to Boolean]
**weight** | **java.math.BigDecimal** | The weight the bond carried in the fit: 1, or 0 for a bond flagged as an outlier. | [optional] [default to java.math.BigDecimal]
**outlierDistance** | **java.math.BigDecimal** | When the curve was fitted with excludeOutliers: how far the yield of the bond is from the curve  fitted without it, in band-widths of the bond. A bond further away than the outlier threshold of the curve is flagged as an outlier.  For a bond with no band, or one narrower than a basis point, the unit is the standard deviation the  distance would have by chance, given the scatter of the bonds about the curve. | [optional] [default to java.math.BigDecimal]

```java
import com.finbourne.lusid.model.BuiltCurveBondFit;
import java.util.*;
import java.lang.System;
import java.net.URI;

Integer Index = new Integer("100.00");
@jakarta.annotation.Nullable String Input = "example Input";
OffsetDateTime Maturity = OffsetDateTime.now();
java.math.BigDecimal PriceResidual = new java.math.BigDecimal("100.00");
java.math.BigDecimal YieldResidual = new java.math.BigDecimal("100.00");
Boolean InsideBand = true;
Boolean Outlier = true;
java.math.BigDecimal Weight = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal OutlierDistance = new java.math.BigDecimal("100.00");


BuiltCurveBondFit builtCurveBondFitInstance = new BuiltCurveBondFit()
    .Index(Index)
    .Input(Input)
    .Maturity(Maturity)
    .PriceResidual(PriceResidual)
    .YieldResidual(YieldResidual)
    .InsideBand(InsideBand)
    .Outlier(Outlier)
    .Weight(Weight)
    .OutlierDistance(OutlierDistance);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
