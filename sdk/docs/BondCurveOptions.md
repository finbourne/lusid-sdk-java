# com.finbourne.lusid.model.BondCurveOptions
Options for how the curve of a BondCurveData is fitted to its bonds and extrapolated past the last of them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**method** | **String** | The form of the fitted curve.  PenalisedSpline: a spline on the instantaneous forward rate with a penalty on its curvature. Needs at least 4 bonds.  NelsonSiegelSvensson: the six-parameter Nelson-Siegel-Svensson forward curve. Needs at least 6 bonds.     Supported string (enumeration) values are: [PenalisedSpline, NelsonSiegelSvensson]. Default value: PenalisedSpline. | [optional] [default to String]
**fitTolerance** | **java.math.BigDecimal** | The fit tolerance, in basis points of yield, given to every bond that has no band of its own.  LUSID returns the smoothest curve that prices every bond inside its band. When omitted, and  &#x60;strictWithinBand&#x60; is false, the smoothing level is chosen by generalised cross-validation.  With cross-validation, a change to one bond can move the whole curve. Set a fit tolerance for a  steadier curve: a change to one bond then moves the curve far less. | [optional] [default to java.math.BigDecimal]
**excludeOutliers** | **Boolean** | When true, each bond is judged against the curve fitted without it. A bond whose yield is more than  &#x60;outlierThreshold&#x60; of its band-widths from that curve is flagged as an outlier in the fit diagnostics and  left out of the fit. The bond furthest out is flagged first and the others are judged again without it,  until none is beyond the threshold or one bond in five has been flagged.  A band-width is the full width of the bond&#39;s band: twice the fit tolerance, or its bid to ask width.  For a bond with no band, the unit is the standard deviation that distance would have by chance, given the  scatter of the bonds about the curve. A flagged bond does not fail &#x60;strictWithinBand&#x60;.  This is for a bond whose stated price is stale or wrong. A curve with this option set may have at most  100 constituents. Default value: false. | [optional] [default to Boolean]
**outlierThreshold** | **java.math.BigDecimal** | How many band-widths from the curve fitted without it a bond&#39;s yield must be for the bond to be flagged  as an outlier. Used only when &#x60;excludeOutliers&#x60; is true. Must be above 0. Default value: 5. | [optional] [default to java.math.BigDecimal]
**strictWithinBand** | **Boolean** | When true, the curve is the smoothest that prices every bond inside its band. When there is no such curve  the build fails and names the bonds that cannot be fitted. Default value: false. | [optional] [default to Boolean]
**backExtrapolationType** | **String** | What happens past the last bond.  Flat: the forward rate is held flat.  SmithWilson: the fitted curve is used up to the last liquid point, and past it the forward rate converges to  the ultimate forward rate. Requires &#x60;smithWilson&#x60;.     Supported string (enumeration) values are: [Flat, SmithWilson]. Default value: Flat. | [optional] [default to String]
**smithWilson** | [**SmithWilsonOptions**](SmithWilsonOptions.md) |  | [optional] [default to SmithWilsonOptions]

```java
import com.finbourne.lusid.model.BondCurveOptions;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String Method = "example Method";
@jakarta.annotation.Nullable java.math.BigDecimal FitTolerance = new java.math.BigDecimal("100.00");
Boolean ExcludeOutliers = true;
java.math.BigDecimal OutlierThreshold = new java.math.BigDecimal("100.00");
Boolean StrictWithinBand = true;
@jakarta.annotation.Nullable String BackExtrapolationType = "example BackExtrapolationType";
SmithWilsonOptions SmithWilson = new SmithWilsonOptions();


BondCurveOptions bondCurveOptionsInstance = new BondCurveOptions()
    .Method(Method)
    .FitTolerance(FitTolerance)
    .ExcludeOutliers(ExcludeOutliers)
    .OutlierThreshold(OutlierThreshold)
    .StrictWithinBand(StrictWithinBand)
    .BackExtrapolationType(BackExtrapolationType)
    .SmithWilson(SmithWilson);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
