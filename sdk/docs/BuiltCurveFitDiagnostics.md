# com.finbourne.lusid.model.BuiltCurveFitDiagnostics
How well a curve fitted to bonds fits them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**method** | **String** | The form of the fitted curve: PenalisedSpline or NelsonSiegelSvensson. | [optional] [default to String]
**smoothingLevel** | **java.math.BigDecimal** | The smoothing level the curve was fitted at. Zero for NelsonSiegelSvensson, which has none. | [optional] [default to java.math.BigDecimal]
**rmsYieldError** | **java.math.BigDecimal** | The root-mean-square of the yield residuals of the bonds in the fit, as a decimal: 0.0001 is one basis point.  A bond flagged as an outlier is not counted; its own residual is reported with the bond. | [optional] [default to java.math.BigDecimal]
**maxYieldError** | **java.math.BigDecimal** | The largest yield residual of any bond in the fit, ignoring its sign, as a decimal.  A bond flagged as an outlier is not counted; its own residual is reported with the bond. | [optional] [default to java.math.BigDecimal]
**iterations** | **Integer** | The number of solver iterations the fit took. | [optional] [default to Integer]
**roughness** | **java.math.BigDecimal** | The roughness of the fitted forward rates: the integral of the square of their second derivative. | [optional] [default to java.math.BigDecimal]
**outlierCapReached** | **Boolean** | True when the curve was fitted with excludeOutliers and the flagging of outliers stopped at its cap of one  bond in five while another bond was still beyond the outlier threshold. That bond is in the fit. | [optional] [default to Boolean]
**convergenceSpeed** | **java.math.BigDecimal** | The Smith-Wilson convergence speed used, when the curve is extrapolated by Smith-Wilson. | [optional] [default to java.math.BigDecimal]
**bonds** | [**List&lt;BuiltCurveBondFit&gt;**](BuiltCurveBondFit.md) | The fit of each bond, in the order of the constituents of the curve. | [optional] [default to List<BuiltCurveBondFit>]

```java
import com.finbourne.lusid.model.BuiltCurveFitDiagnostics;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String Method = "example Method";
java.math.BigDecimal SmoothingLevel = new java.math.BigDecimal("100.00");
java.math.BigDecimal RmsYieldError = new java.math.BigDecimal("100.00");
java.math.BigDecimal MaxYieldError = new java.math.BigDecimal("100.00");
Integer Iterations = new Integer("100.00");
java.math.BigDecimal Roughness = new java.math.BigDecimal("100.00");
Boolean OutlierCapReached = true;
@jakarta.annotation.Nullable java.math.BigDecimal ConvergenceSpeed = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable List<BuiltCurveBondFit> Bonds = new List<BuiltCurveBondFit>();


BuiltCurveFitDiagnostics builtCurveFitDiagnosticsInstance = new BuiltCurveFitDiagnostics()
    .Method(Method)
    .SmoothingLevel(SmoothingLevel)
    .RmsYieldError(RmsYieldError)
    .MaxYieldError(MaxYieldError)
    .Iterations(Iterations)
    .Roughness(Roughness)
    .OutlierCapReached(OutlierCapReached)
    .ConvergenceSpeed(ConvergenceSpeed)
    .Bonds(Bonds);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
